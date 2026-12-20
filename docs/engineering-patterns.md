# Engineering Patterns (Illustrative Examples)

> **Scope Note:** Every snippet below is a **freshly written, standalone, generic illustration** of engineering patterns used across Ouron — not verbatim production source code. No credentials, proprietary prompts, or private business logic are included.

---

## 1. Constant-Time HMAC-SHA256 Webhook Verification

Prevents forged webhook payloads and timing side-channel leaks using standard library `hmac.compare_digest`.

```python
import hashlib
import hmac


def verify_hmac_signature(raw_body: bytes, provided_sig: str, secret: str) -> bool:
    """Verify an HMAC-SHA256 webhook signature in constant time."""
    if not raw_body or not provided_sig or not secret:
        return False

    cleaned = provided_sig.strip()
    if cleaned.startswith("sha256="):
        cleaned = cleaned[7:]

    expected = hmac.new(
        secret.encode("utf-8"),
        raw_body,
        hashlib.sha256,
    ).hexdigest()

    return hmac.compare_digest(expected, cleaned)
```

---

## 2. Two-Layer Idempotent Webhook Deduplication

Webhook providers frequently retry on slow responses. Combining an in-memory TTL cache with a shared marker prevents duplicate side effects (double sends, double allocations) across restarts or workers.

```python
import time
from typing import Dict


class IdempotencyGuard:
    def __init__(self, ttl_seconds: int = 300):
        self.ttl_seconds = ttl_seconds
        self._seen: Dict[str, float] = {}

    def seen_or_mark(self, event_key: str) -> bool:
        """Return True if event_key was already processed within ttl_seconds."""
        if not event_key:
            return False

        now = time.monotonic()
        # Opportunistic cleanup of expired keys
        expired = [k for k, ts in self._seen.items() if now - ts >= self.ttl_seconds]
        for k in expired:
            self._seen.pop(k, None)

        if event_key in self._seen:
            return True

        self._seen[event_key] = now
        return False
```

---

## 3. Opaque, Scoped Download Token Generator & Parser

Encodes lightweight routing metadata (`tenant:order:index`) alongside a 256-bit random secret so lookups run in `O(1)` time without exposing sequential IDs or allowing token guessing.

```python
import base64
import hmac
import secrets
from datetime import datetime, timezone
from typing import Optional, Tuple


def generate_scoped_token(tenant_id: int, resource_id: int, item_index: int) -> str:
    header = f"{tenant_id}:{resource_id}:{item_index}".encode("utf-8")
    header_b64 = base64.urlsafe_b64encode(header).decode("ascii").rstrip("=")
    nonce = secrets.token_urlsafe(32)  # ~256 bits of entropy
    return f"{header_b64}.{nonce}"


def parse_scoped_token(token: str) -> Optional[Tuple[int, int, int, str]]:
    if not token or "." not in token:
        return None
    try:
        header_b64, nonce = token.split(".", 1)
        if len(nonce) < 16:
            return None
        padded = header_b64 + "=" * (-len(header_b64) % 4)
        parts = base64.urlsafe_b64decode(padded).decode("utf-8").split(":")
        if len(parts) != 3:
            return None
        return int(parts[0]), int(parts[1]), int(parts[2]), token
    except Exception:
        return None


def is_token_valid(expected: str, provided: str, expires_at_iso: Optional[str]) -> bool:
    if not expected or not provided or not hmac.compare_digest(expected, provided):
        return False
    if expires_at_iso:
        exp = datetime.fromisoformat(expires_at_iso.replace("Z", "+00:00"))
        if exp.tzinfo is None:
            exp = exp.replace(tzinfo=timezone.utc)
        if datetime.now(timezone.utc) > exp:
            return False
    return True
```

---

## 4. Path-Traversal Guard for Tenant-Scoped File Storage

Ensures user-supplied or stored paths can never escape the owning tenant's private storage directory (preventing cross-tenant reads or `../../etc/passwd` traversal).

```python
from pathlib import Path
from typing import Optional


def resolve_tenant_file(base_root: Path, tenant_id: int, relative_key: str) -> Optional[Path]:
    """Return resolved file Path strictly confined to base_root/tenant_id, or None."""
    if not relative_key:
        return None
    try:
        tenant_dir = (base_root / str(int(tenant_id))).resolve()
        candidate = (base_root / relative_key.lstrip("/\\")).resolve()
        candidate.relative_to(tenant_dir)  # Raises ValueError on escape
        return candidate if candidate.is_file() else None
    except (ValueError, OSError):
        return None
```

---

## 5. Atomic & Idempotent Resource Allocation Under Concurrency

Demonstrates how to allocate finite single-use items (such as voucher or license codes) safely under concurrent async checkouts without double-issuing on retried webhooks.

```python
import asyncio
from dataclasses import dataclass, field
from typing import Dict, List


@dataclass
class KeyPool:
    available: List[str] = field(default_factory=list)
    allocated: List[dict] = field(default_factory=list)


class ConcurrentPoolAllocator:
    def __init__(self):
        self._locks: Dict[int, asyncio.Lock] = {}

    def _lock_for(self, tenant_id: int) -> asyncio.Lock:
        if tenant_id not in self._locks:
            self._locks[tenant_id] = asyncio.Lock()
        return self._locks[tenant_id]

    async def allocate(self, tenant_id: int, pool: KeyPool, order_id: int, qty: int) -> List[str]:
        async with self._lock_for(tenant_id):
            # Idempotency: return keys already assigned to this order
            existing = [entry["key"] for entry in pool.allocated if entry["order_id"] == order_id]
            if len(existing) >= qty:
                return existing[:qty]

            needed = qty - len(existing)
            issued = pool.available[:needed]
            pool.available = pool.available[needed:]
            for key in issued:
                pool.allocated.append({"key": key, "order_id": order_id})

            return existing + issued
```

---

## 6. Authoritative Server-Side Cart Classification

Illustrates why checkout always ignores client-supplied prices and shipping flags, recomputing totals and fulfillment mode directly from the catalog.

```python
from typing import Dict, List, Tuple


def compute_authoritative_cart(
    requested_items: List[dict],
    catalog: Dict[str, dict],
    carrier_price: float,
    free_shipping_threshold: float,
) -> Tuple[dict, List[dict]]:
    verified = []
    physical_subtotal = 0.0
    digital_subtotal = 0.0

    for item in requested_items:
        product = catalog.get(str(item.get("id", "")))
        if not product:
            raise ValueError("Item not found in active catalog")

        qty = max(1, min(100, int(item.get("qty", 1))))
        unit_price = float(product["price"])  # Never trust client-supplied price
        is_digital = bool(product.get("is_digital", False))

        line_total = round(unit_price * qty, 2)
        if is_digital:
            digital_subtotal += line_total
        else:
            physical_subtotal += line_total

        verified.append({
            "id": product["id"],
            "qty": qty,
            "unit_price": unit_price,
            "is_digital": is_digital,
        })

    has_digital = digital_subtotal > 0 or any(i["is_digital"] for i in verified)
    has_physical = physical_subtotal > 0 or any(not i["is_digital"] for i in verified)
    requires_shipping = has_physical

    if not requires_shipping:
        shipping_cost = 0.0
        mode = "digital"
    else:
        mode = "mixed" if has_digital else "physical"
        qualifies_free = free_shipping_threshold > 0 and physical_subtotal >= free_shipping_threshold
        shipping_cost = 0.0 if qualifies_free else round(carrier_price, 2)

    subtotal = round(physical_subtotal + digital_subtotal, 2)
    summary = {
        "fulfillment_type": mode,
        "requires_shipping": requires_shipping,
        "subtotal": subtotal,
        "shipping_cost": shipping_cost,
        "total": round(subtotal + shipping_cost, 2),
    }
    return summary, verified
```

---

## 7. Server-Sent Events (SSE) Streaming Endpoint Pattern

Shows the keep-alive heartbeat pattern used to push real-time order and inbox updates to browser clients cleanly without aggressive short polling.

```python
import asyncio
import json
from typing import AsyncIterator


async def sse_event_stream(queue: asyncio.Queue, heartbeat_sec: float = 20.0) -> AsyncIterator[str]:
    """Yield SSE frames with periodic keep-alive comments for proxy compatibility."""
    yield "retry: 3000\n\n"
    while True:
        try:
            event = await asyncio.wait_for(queue.get(), timeout=heartbeat_sec)
            yield f"data: {json.dumps(event)}\n\n"
        except asyncio.TimeoutError:
            # Comment frame keeps proxies/load-balancers from closing idle streams
            yield ": heartbeat\n\n"
```

---

## 8. Tenant-Scoped Cache Invalidation Pattern

Keeps read-heavy catalog and config lookups fast while ensuring updates propagate immediately for the affected tenant without flushing unrelated workspaces.

```python
import time
from typing import Any, Dict, Optional, Tuple


class TenantTTLCache:
    def __init__(self, ttl_seconds: int = 120):
        self.ttl_seconds = ttl_seconds
        self._store: Dict[Tuple[int, str], Tuple[float, Any]] = {}

    def get(self, tenant_id: int, key: str) -> Optional[Any]:
        entry = self._store.get((tenant_id, key))
        if not entry:
            return None
        expires_at, value = entry
        if time.monotonic() >= expires_at:
            self._store.pop((tenant_id, key), None)
            return None
        return value

    def set(self, tenant_id: int, key: str, value: Any) -> None:
        self._store[(tenant_id, key)] = (time.monotonic() + self.ttl_seconds, value)

    def invalidate_tenant(self, tenant_id: int) -> None:
        stale_keys = [k for k in self._store if k[0] == tenant_id]
        for k in stale_keys:
            self._store.pop(k, None)
```
