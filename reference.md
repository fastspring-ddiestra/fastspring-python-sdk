# Reference
## Accounts
<details><summary><code>client.accounts.<a href="src/dfs/accounts/client.py#L39-L138">list</a>(...) -> GetAllAccounts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of your accounts.

If no parameters are sent, the operation will return an array of account IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.accounts.list(
    email="first.last@domain.com",
    custom="customKey",
    global_="ab-Cd9e8F6ghiJ-Okl3M3n",
    order_id="aAB0cdefGHiJkL0m8n8OpQ",
    order_reference="ABC230906-7581-30108",
    subscription_id="84a1bCDEf86g_-HijK_LMN",
    products="product-testing",
    refunds="true",
    limit=50,
    page=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**email:** `typing.Optional[str]` — Only return accounts with the given email address.
    
</dd>
</dl>

<dl>
<dd>

**custom:** `typing.Optional[str]` — Only return accounts with the given custom lookup key.
    
</dd>
</dl>

<dl>
<dd>

**global:** `typing.Optional[str]` — Only return accounts with the given global lookup key.
    
</dd>
</dl>

<dl>
<dd>

**order_id:** `typing.Optional[str]` — Only return accounts with the given order ID.
    
</dd>
</dl>

<dl>
<dd>

**order_reference:** `typing.Optional[str]` — Only return accounts with the given order reference.
    
</dd>
</dl>

<dl>
<dd>

**subscription_id:** `typing.Optional[str]` — Only return accounts with the given subscription ID.
    
</dd>
</dl>

<dl>
<dd>

**products:** `typing.Optional[str]` — Only return accounts with the given product ID.
    
</dd>
</dl>

<dl>
<dd>

**subscriptions:** `typing.Optional[ListAccountsRequestSubscriptions]` — Only return accounts with subscriptions in the corresponding state.
    
</dd>
</dl>

<dl>
<dd>

**refunds:** `typing.Optional[str]` — Only return accounts that include refunds. You can only pass the value 'true' for this parameter.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[float]` — A limit on the number of objects to be returned per page (default limit is 50).
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[float]` — Specify which page of results should be returned.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="src/dfs/accounts/client.py#L140-L194">create</a>(...) -> CreateOneAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new account object.

When you create an account, we recommend to include the customer's country. Some transactions may fail if you do not include it, as this field is required for specific payment methods.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.accounts import CreateOneAccountRequestContact

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.accounts.create(
    contact=CreateOneAccountRequestContact(
        first="First",
        last="Last",
        email="first.last@domain.com",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**contact:** `CreateOneAccountRequestContact` 
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Two-letter language code (<a href="https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes">ISO 639</a>).
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Two-letter country code (<a href="https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2">ISO 3166-1 alpha-2</a>).
    
</dd>
</dl>

<dl>
<dd>

**lookup:** `typing.Optional[CreateOneAccountRequestLookup]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="src/dfs/accounts/client.py#L196-L226">retrieve</a>(...) -> GetOneAccount</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the details of an account with the given `account_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.accounts.retrieve(
    account_id="abcDEFgHiJklM1N-3OP9q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**account_id:** `str` — Unique identifier for the account.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="src/dfs/accounts/client.py#L228-L294">update</a>(...) -> UpdateOneAccountResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an account by setting the values of the parameters passed. Any parameters not provided are left unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.accounts.update(
    account_id="account_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**account_id:** `str` — Unique identifier for the account.
    
</dd>
</dl>

<dl>
<dd>

**contact:** `typing.Optional[UpdateOneAccountRequestContact]` 
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[str]` — Two-letter language code (<a href="https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes">ISO 639</a>).
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — Two-letter country code (<a href="https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2">ISO 3166-1 alpha-2</a>).
    
</dd>
</dl>

<dl>
<dd>

**lookup:** `typing.Optional[UpdateOneAccountRequestLookup]` 
    
</dd>
</dl>

<dl>
<dd>

**address:** `typing.Optional[UpdateOneAccountRequestAddress]` — Account holder address information
    
</dd>
</dl>

<dl>
<dd>

**tax_exemption_data:** `typing.Optional[str]` — Tax exemption information for the account
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.accounts.<a href="src/dfs/accounts/client.py#L296-L339">retrieve_authenticate</a>(...) -> AuthenticateAccount</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the URL of a customer's Account Management Portal.

To direct customers to land on the **Subscriptions** tab instead of the **Orders** tab, append <code>#/subscriptions</code> to the URL returned in the API response.       
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.accounts.retrieve_authenticate(
    account_id="abcDEFgHiJklM1N-3OP9q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**account_id:** `str` — Unique identifier for the account.
    
</dd>
</dl>

<dl>
<dd>

**session_expire_minutes:** `typing.Optional[int]` — Duration in minutes for the authenticated session. Minimum 1, maximum 44640 (31 days), default 1440 (24 hours).
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Coupons
<details><summary><code>client.coupons.<a href="src/dfs/coupons/client.py#L43-L72">list</a>() -> ListCouponsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an array of all coupon path identifiers.

**Note:** Returns path identifiers only — not full coupon objects.
Use `GET /coupons/{coupon_id}` to retrieve full details for a specific
coupon. Expansion is not supported on this endpoint.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.coupons.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="src/dfs/coupons/client.py#L74-L269">create</a>(...) -> CreateCouponsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new coupon or updates an existing one. The operation is
determined automatically based on whether the `coupon` path identifier
already exists — no separate update endpoint is required.

The `action` field in the response confirms which operation was
performed: `coupon.create` or `coupon.update`.

**Warning:** Including the `codes` array in an update request
permanently replaces all existing codes. Omit the `codes` field to
preserve existing codes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient, DiscountConfig, DiscountConfigAmount, Availability
from dfs.environment import DFSClientEnvironment
from dfs.coupons import CouponRequestReason

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.coupons.create(
    coupon="summer-sale-2026",
    order_level_discount=True,
    discount=DiscountConfig(
        type="flat",
        amount=DiscountConfigAmount(
            usd=10,
            eur=9,
            gbp=8,
        ),
    ),
    reason=CouponRequestReason(
        en="Summer Sale — $10 off your order",
    ),
    limit=500,
    available=Availability(
        start="2026-06-01",
        end="2026-08-31",
    ),
    codes=[
        "SUMMER10"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coupon:** `str` — Unique coupon path identifier. Accepts alphanumeric characters, hyphens, and underscores only.
    
</dd>
</dl>

<dl>
<dd>

**order_level_discount:** `typing.Optional[bool]` 

**(Beta)** Applies the discount to the entire order subtotal
rather than individual line items. The discount is proportionally
allocated across eligible items, excluding add-ons and fees.
Taxes are calculated after the discount is applied.

**This field is part of the closed, invite-only Order-Level
Coupons beta.** Only accounts enrolled in the beta can set this
field to `true`.

When `true`, the following values are server-enforced regardless
of what is sent in the request:

| Field | Enforced value |
|---|---|
| `combine` | `true` |
| `applyDiscountImmediately` | `true` |
| `discountPeriodCount` | `1` |

The `discount.type` must be `flat` when `orderLevelDiscount`
is `true`.
    
</dd>
</dl>

<dl>
<dd>

**has_multi_discount:** `typing.Optional[bool]` 

Enables multi-tier discount mode for tiered subscription offers.
When `true`, the `discounts` array is required in place of the
`discount` object. Cannot be `true` if `orderLevelDiscount`
is `true`.
    
</dd>
</dl>

<dl>
<dd>

**discount:** `typing.Optional[DiscountConfig]` 
    
</dd>
</dl>

<dl>
<dd>

**discounts:** `typing.Optional[typing.List[MultiDiscountTier]]` 

Array of multi-tier discount configurations. Required when
`hasMultiDiscount` is `true`. Tiers are automatically sorted
descending by duration.

Constraints:
- Must contain between 2 and 25 tiers.
- A product path may only appear in one tier.
- At most one tier may omit the `products` array (applies to
  all products).
    
</dd>
</dl>

<dl>
<dd>

**discount_period_count:** `typing.Optional[int]` 

Number of billing periods the discount applies to. Accepts
values from `0` to `365`. `0` is treated as unlimited and
stored as `null` in the response.

Ignored and forced to `1` when `orderLevelDiscount` is `true`.
    
</dd>
</dl>

<dl>
<dd>

**apply_discount_immediately:** `typing.Optional[bool]` 

Applies the discount starting in the first billing period rather
than the next renewal period. Requires a feature flag on your
account.

Ignored and forced to `true` when `orderLevelDiscount` is `true`.
    
</dd>
</dl>

<dl>
<dd>

**combine:** `typing.Optional[bool]` — Allows this discount to stack with other active discounts. Forced to `true` when `orderLevelDiscount` is `true`.
    
</dd>
</dl>

<dl>
<dd>

**auto_select_discount:** `typing.Optional[bool]` 

Automatically selects the most favorable discount for the
customer when multiple discounts are applicable. Only applies
when `combine` is `false`. Requires a feature flag on your
account.

**Note:** This field is accepted without error but has no effect
until the feature flag is enabled. It is not returned in GET
responses.
    
</dd>
</dl>

<dl>
<dd>

**reason:** `typing.Optional[CouponRequestReason]` 

Localized description of the discount, visible to customers at
checkout. Provide each translation as a key-value pair using the
ISO 639-1 language code as the key (e.g. `en`, `de`, `fr`).
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` 

Maximum number of times this discount can be applied across all
customers and codes. `0` means unlimited.

**Note:** This value is returned as a string in GET responses.
`0` sent → `""` received. Both represent unlimited.
    
</dd>
</dl>

<dl>
<dd>

**available:** `typing.Optional[Availability]` 
    
</dd>
</dl>

<dl>
<dd>

**codes:** `typing.Optional[typing.List[str]]` 

Coupon codes that activate this discount at checkout.

**Code handling**

- **Case:** Codes are normalized to uppercase on storage.
  `summer10` and `SUMMER10` are stored as the same code.
- **Duplicates:** Duplicate codes within this array are
  accepted without error and echoed verbatim in the response,
  but storage silently dedupes (case-insensitively) to a
  single entry per unique code. Call
  `GET /coupons/{coupon_id}/codes` after the write to
  confirm the stored state.
- **Format:** Alphanumeric characters, hyphens, and
  underscores only. Spaces and other special characters are
  rejected.
    
</dd>
</dl>

<dl>
<dd>

**products:** `typing.Optional[typing.List[str]]` — Product path identifiers this discount applies to. An empty array applies the discount to all eligible products.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="src/dfs/coupons/client.py#L271-L310">retrieve</a>(...) -> CouponResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns full details for a specific coupon by its path identifier.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.coupons.retrieve(
    coupon_id="summer-sale-2026",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coupon_id:** `str` — The unique path identifier for the coupon.
    
</dd>
</dl>

<dl>
<dd>

**expand:** `typing.Optional[bool]` — When `true`, expands product path identifiers to full product objects in the `products` array of the response.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="src/dfs/coupons/client.py#L312-L378">create_codes</a>(...) -> AddCodesSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Adds new codes to an existing coupon. This operation is additive —
existing codes are preserved and the new codes are appended.

**Code handling**

- **Case:** Codes are normalized to uppercase on storage. `summer10`
  and `SUMMER10` are treated as the same code.
- **Duplicates:** Duplicate codes within a single request are
  accepted without error and echoed verbatim in the response, but
  storage silently dedupes to a single entry per unique
  (case-insensitive) code. Call
  `GET /coupons/{coupon_id}/codes` after a write to confirm the
  stored state.
- **Format:** Codes must contain only alphanumeric characters,
  hyphens, and underscores. Spaces and other special characters
  are rejected.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.coupons.create_codes(
    coupon_id="summer-sale-2026",
    codes=[
        "SUMMER10",
        "SUMMER20",
        "SUMMER30"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coupon_id:** `str` — The unique path identifier for the coupon.
    
</dd>
</dl>

<dl>
<dd>

**codes:** `typing.List[str]` 

Coupon codes to add to the coupon.

**Code handling**

- **Case:** Codes are normalized to uppercase on storage.
  `summer10` and `SUMMER10` are stored as the same code.
- **Duplicates:** Duplicate codes within a single request do
  not cause the request to be rejected. The API accepts the
  request, returns `result: success`, and echoes every
  submitted code verbatim in the response. However, storage
  silently dedupes (case-insensitively) to a single entry per
  unique code. Call `GET /coupons/{coupon_id}/codes`
  after the write to confirm the stored state.
- **Format:** Alphanumeric characters, hyphens, and
  underscores only. Spaces and other special characters are
  rejected.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.<a href="src/dfs/coupons/client.py#L380-L416">delete</a>(...) -> DeleteCouponSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes a coupon by its path identifier.

**Warning:** A coupon cannot be deleted while it has active codes.
Remove all codes first using `DELETE /coupons/{coupon_id}/codes`,
then delete the coupon.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.coupons.delete(
    coupon_id="summer-sale-2026",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coupon_id:** `str` — The unique path identifier for the coupon.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Events
<details><summary><code>client.events.<a href="src/dfs/events/client.py#L32-L92">list_processed</a>(...) -> GetEventsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of processed events within a specific time range.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.events.list_processed(
    begin=datetime.date.fromisoformat("2025-01-01"),
    end=datetime.date.fromisoformat("2025-01-31"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**days:** `typing.Optional[int]` — The number of days for which the data is requested, with a maximum of 30 days. The /events endpoint does not return events that are more than 30 days old. Send either `days` or `begin`; when `days` is present it takes precedence and `begin`/`end` are ignored. Without either, the API returns 200 with `result` `error` ("Begin required.").
    
</dd>
</dl>

<dl>
<dd>

**begin:** `typing.Optional[datetime.date]` 

Filter boundary date. Accepts two formats:
- Date string: YYYY-MM-DD (e.g., 2025-01-15)
- Epoch milliseconds: Unix timestamp in milliseconds (e.g., 1705276800000)
    
</dd>
</dl>

<dl>
<dd>

**end:** `typing.Optional[datetime.date]` 

Filter boundary date. Accepts two formats:
- Date string: YYYY-MM-DD (e.g., 2025-01-15)
- Epoch milliseconds: Unix timestamp in milliseconds (e.g., 1705276800000)
    
</dd>
</dl>

<dl>
<dd>

**webhook:** `typing.Optional[str]` — Filter events by webhook endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.events.<a href="src/dfs/events/client.py#L94-L156">list_unprocessed</a>(...) -> GetEventsResponseUnprocessed</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of unprocessed events within a specific time range.

After you retrieve a missed event, you can mark it as processed by posting to the `/events` endpoint.  
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.events.list_unprocessed(
    begin=datetime.date.fromisoformat("2025-01-01"),
    end=datetime.date.fromisoformat("2025-01-31"),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**days:** `typing.Optional[int]` — The number of days for which the data is requested, with a maximum of 30 days. The /events endpoint does not return events that are more than 30 days old. Send either `days` or `begin`; when `days` is present it takes precedence and `begin`/`end` are ignored. Without either, the API returns 200 with `result` `error` ("Begin required.").
    
</dd>
</dl>

<dl>
<dd>

**begin:** `typing.Optional[datetime.date]` 

Filter boundary date. Accepts two formats:
- Date string: YYYY-MM-DD (e.g., 2025-01-15)
- Epoch milliseconds: Unix timestamp in milliseconds (e.g., 1705276800000)
    
</dd>
</dl>

<dl>
<dd>

**end:** `typing.Optional[datetime.date]` 

Filter boundary date. Accepts two formats:
- Date string: YYYY-MM-DD (e.g., 2025-01-15)
- Epoch milliseconds: Unix timestamp in milliseconds (e.g., 1705276800000)
    
</dd>
</dl>

<dl>
<dd>

**webhook:** `typing.Optional[str]` — Filter events by webhook endpoint ID
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.events.<a href="src/dfs/events/client.py#L158-L194">update</a>(...) -> EventsUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Marks an event with the given `event_id` as either **processed** or **unprocessed**.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.events.update(
    event_id="ABCDEFGHIJK1LMNOPQR2STUV3WXYZAB",
    processed=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**event_id:** `str` — The unique identifier for the event.
    
</dd>
</dl>

<dl>
<dd>

**processed:** `bool` — Indicates whether the event has been processed.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Invoices
<details><summary><code>client.invoices.<a href="src/dfs/invoices/client.py#L34-L197">create</a>(...) -> InvoicePostResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates and finalizes a new invoice with custom contacts, items, pricing, and optional payment configuration.

This endpoint returns a detailed invoice object, including totals, payment URLs, and contact metadata, based on the request body provided.      
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.invoices import InvoiceRequestContactsItem, InvoiceRequestContact, InvoiceRequestContactsItemAddress, InvoiceRequestContactsItemOrganization, InvoiceRequestInvoiceItemsItem
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.invoices.create(
    currency_code="USD",
    language_code="en",
    auto_convert_payment_currency=True,
    contacts=[
        InvoiceRequestContactsItem(
            contact_type="deliverTo",
            contact=InvoiceRequestContact(
                email="recipient@example.com",
                first_name="John",
                last_name="Smith",
                phone_number="+1 555 000-0001",
                company_name="Example Company",
                website="https://example.com",
            ),
            address=InvoiceRequestContactsItemAddress(
                address_line1="123 Main Street",
                address_line2="Suite 100",
                city="Metropolis",
                postal_code="12345",
                country="US",
            ),
            organization=InvoiceRequestContactsItemOrganization(
                organization_name="Example Company",
                organization_type="S Corporation",
            ),
        ),
        InvoiceRequestContactsItem(
            contact_type="billTo",
            contact=InvoiceRequestContact(
                email="billing@example.com",
                first_name="Jane",
                last_name="Doe",
                phone_number="+1 555 000-0002",
                company_name="Sample Corp",
                website="https://samplecorp.example",
                full_name="Jane Doe",
            ),
            address=InvoiceRequestContactsItemAddress(
                address_line1="456 Elm Street",
                address_line2="Building B",
                city="Gotham",
                region="CA",
                postal_code="90210",
                country="US",
            ),
            organization=InvoiceRequestContactsItemOrganization(
                organization_name="Sample Corp",
                organization_type="Corporation",
                organization_reference="REF-001",
            ),
        )
    ],
    due_date=datetime.datetime.fromisoformat("2026-12-01T00:00:00+00:00"),
    invoice_note="Sample invoice note for reference.",
    invoice_items=[
        InvoiceRequestInvoiceItemsItem(
            product_path="sample-product",
            quantity=4,
            sku="SKU-123",
            use_catalog_pricing=True,
            display="Sample Product Display Name",
            summary="Short product summary here.",
            extended_item_description="Extended product description with additional details.",
        )
    ],
    payment_method="CARD",
    mode="TEST",
    tags_json="{\"costCenter\": \"CC-1042\", \"purchaseOrder\": \"PO-2026-Q2-0042\"}",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**currency_code:** `str` — ISO 4217 currency code used for the invoice.
    
</dd>
</dl>

<dl>
<dd>

**contacts:** `typing.List[InvoiceRequestContactsItem]` — Billing and delivery contact details for the invoice.
    
</dd>
</dl>

<dl>
<dd>

**invoice_items:** `typing.List[InvoiceRequestInvoiceItemsItem]` — Line items (products/services) included in the invoice.
    
</dd>
</dl>

<dl>
<dd>

**payment_method:** `str` — Payment method to use. Common values include CARD, PAYPAL, WIRE, ACH. Refer to FastSpring dashboard for the full list of supported methods.
    
</dd>
</dl>

<dl>
<dd>

**mode:** `InvoiceRequestMode` — Mode used to create the invoice (test or live).
    
</dd>
</dl>

<dl>
<dd>

**language_code:** `typing.Optional[str]` — Language/locale code for the invoice.
    
</dd>
</dl>

<dl>
<dd>

**auto_convert_payment_currency:** `typing.Optional[bool]` — Whether to auto-convert the currency based on the buyer’s location.
    
</dd>
</dl>

<dl>
<dd>

**due_date:** `typing.Optional[datetime.datetime]` — When the invoice is due (ISO 8601 format).
    
</dd>
</dl>

<dl>
<dd>

**invoice_note:** `typing.Optional[str]` — Optional non-structured note for internal or customer use.
    
</dd>
</dl>

<dl>
<dd>

**tags_json:** `typing.Optional[str]` — Stringified JSON object of key-value pairs to attach as metadata to this invoice. Values may be strings or arrays of strings. Must be serialized as a JSON string (not a nested object). Stored on the invoice and returned in both POST and GET responses.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.invoices.<a href="src/dfs/invoices/client.py#L199-L233">retrieve</a>(...) -> InvoiceGetResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the full details of an invoice using its unique `invoiceId`.

This endpoint returns all invoice metadata, contacts, items, organization info, and calculated financial totals including tax, discount, and shipping.    
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.invoices.retrieve(
    invoice_id="ABCD0EF1GHIJKLMNOPQRSTUVWXYZ",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**invoice_id:** `str` — The unique identifier of the invoice to retrieve.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Orders
<details><summary><code>client.orders.<a href="src/dfs/orders/client.py#L35-L136">list</a>(...) -> GetAllOrders</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of your orders by order ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.orders.list(
    begin=datetime.date.fromisoformat("2025-01-01"),
    end=datetime.date.fromisoformat("2025-01-31"),
    products="furious-falcon",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**begin:** `typing.Optional[datetime.date]` — Filters results to include transactions after the specified begin date (in YYYY-MM-DD format). Must be at least one day before the specified end date.
    
</dd>
</dl>

<dl>
<dd>

**days:** `typing.Optional[int]` — Filters results to include transactions within a certain time frame.
    
</dd>
</dl>

<dl>
<dd>

**end:** `typing.Optional[datetime.date]` — Filters results to include transactions before the specified end date (in YYYY-MM-DD format).
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Limits the number of order records returned per page (default is 50 records).
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Specifies the page number of results to be returned; used together with limit to control pagination.
    
</dd>
</dl>

<dl>
<dd>

**products:** `typing.Optional[str]` — Filters results to include only transactions involving the specified product path(s).
    
</dd>
</dl>

<dl>
<dd>

**rebill:** `typing.Optional[bool]` 

Filters results to include or exclude subscription rebill transactions.

If `true`, the results will include subscription rebill transactions.

If `false`, the results will exclude subscription rebill transactions.
    
</dd>
</dl>

<dl>
<dd>

**returns:** `typing.Optional[bool]` — Filters results to include orders with or without returns; response includes returns array with return IDs where applicable.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[ListOrdersRequestScope]` — Filters results to include live transactions, test transactions, or both.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ListOrdersRequestStatus]` 

Filters results by transaction status.

`completed` = successful orders

`canceled` = declined orders

`failed` = transaction failed to complete
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/dfs/orders/client.py#L138-L179">update</a>(...) -> UpdateOrderTagsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates order tags and attributes.

Active subscriptions with these attributes will automatically update to reflect the new tags and attributes.      
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.orders import UpdateOrderTagsRequestOrdersItem

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.orders.update(
    orders=[
        UpdateOrderTagsRequestOrdersItem(
            order="abcDEFgHiJklM1N-3OP9q",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**orders:** `typing.List[UpdateOrderTagsRequestOrdersItem]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.orders.<a href="src/dfs/orders/client.py#L181-L213">retrieve</a>(...) -> GetOrdersById</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of an order with the given `order_id`.

If you specify multiple order IDs in the request, the response will return an array with each order object.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.orders.retrieve(
    order_id="abcDEFgHiJklM1N-3OP9q",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**order_id:** `str` — Unique identifier for the order.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products
<details><summary><code>client.products.<a href="src/dfs/products/client.py#L43-L68">list</a>() -> GetAllProducts</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all product path IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/dfs/products/client.py#L70-L191">create_or_update</a>(...) -> CreateOrUpdateProductsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates products or updates existing products.

If you are creating products in bulk, you can add up to 300 at a time.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.products import CreateoneormorenewproductsRequestProductsItem, CreateoneormorenewproductsRequestProductsItemDisplay, CreateoneormorenewproductsRequestProductsItemPricing, CreateoneormorenewproductsRequestProductsItemPricingPrice, CreateoneormorenewproductsRequestProductsItemPricingDiscountReason, CreateoneormorenewproductsRequestProductsItemPricingReminderNotification, CreateoneormorenewproductsRequestProductsItemPricingOverdueNotification, CreateoneormorenewproductsRequestProductsItemPricingCancellation, CreateoneormorenewproductsRequestProductsItemBadge, CreateoneormorenewproductsRequestProductsItemDescription, CreateoneormorenewproductsRequestProductsItemDescriptionSummary, CreateoneormorenewproductsRequestProductsItemDescriptionAction, CreateoneormorenewproductsRequestProductsItemDescriptionFull, CreateoneormorenewproductsRequestProductsItemFulfillment, CreateoneormorenewproductsRequestProductsItemFulfillmentInstructions, CreateoneormorenewproductsRequestProductsItemAttributes

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.create_or_update(
    products=[
        CreateoneormorenewproductsRequestProductsItem(
            product="new-laptop",
            display=CreateoneormorenewproductsRequestProductsItemDisplay(
                en="New Laptop",
            ),
            pricing=CreateoneormorenewproductsRequestProductsItemPricing(
                price=CreateoneormorenewproductsRequestProductsItemPricingPrice(
                    usd=444.99,
                    eur=899.99,
                ),
                trial=14,
                interval="month",
                interval_length=1,
                quantity_behavior="allow",
                payment_collected=True,
                paid_trial=False,
                quantity_discounts={
                    "10": 25
                },
                discount_reason=CreateoneormorenewproductsRequestProductsItemPricingDiscountReason(
                    en="Seasonal Promotion",
                ),
                discount_duration=1,
                reminder_notification=CreateoneormorenewproductsRequestProductsItemPricingReminderNotification(
                    enabled=True,
                    interval="day",
                    interval_length=3,
                ),
                overdue_notification=CreateoneormorenewproductsRequestProductsItemPricingOverdueNotification(
                    enabled=True,
                    interval="day",
                    interval_length=3,
                    amount=10,
                ),
                cancellation=CreateoneormorenewproductsRequestProductsItemPricingCancellation(
                    interval="month",
                    interval_length=2,
                ),
            ),
            badge=CreateoneormorenewproductsRequestProductsItemBadge(
                en="Best Value",
            ),
            rank=1,
            description=CreateoneormorenewproductsRequestProductsItemDescription(
                summary=CreateoneormorenewproductsRequestProductsItemDescriptionSummary(
                    en="A lightweight, high-performance laptop.",
                ),
                action=CreateoneormorenewproductsRequestProductsItemDescriptionAction(
                    en="Buy now to experience unparalleled portability.",
                ),
                full=CreateoneormorenewproductsRequestProductsItemDescriptionFull(
                    en="The New Laptop is designed for students and professionals on the go.",
                ),
            ),
            fulfillment=CreateoneormorenewproductsRequestProductsItemFulfillment(
                instructions=CreateoneormorenewproductsRequestProductsItemFulfillmentInstructions(
                    en="Ships within 2-3 business days.",
                    es="Se envía en 2-3 días hábiles.",
                ),
            ),
            image="https://example.com/images/new-laptop.jpg",
            format="digital",
            sku="sku-98765",
            attributes=CreateoneormorenewproductsRequestProductsItemAttributes(
                color="Silver",
                storage="512GB SSD",
            ),
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**products:** `typing.List[CreateoneormorenewproductsRequestProductsItem]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/dfs/products/client.py#L193-L225">retrieve</a>(...) -> GetProductsByPth</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of an existing product with the given `product_path`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.retrieve(
    product_path="premium-laptop",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_path:** `str` — Unique identifier to reference a specific product, also known as the product path ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/dfs/products/client.py#L227-L259">delete</a>(...) -> DeleteProductSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Deletes a product with the given `product_path`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.delete(
    product_path="premium-laptop",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_path:** `str` — Unique identifier to reference a specific product, also known as the product path ID.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.<a href="src/dfs/products/client.py#L261-L329">preview_tax</a>(...) -> TaxResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Preview estimated indirect taxes (VAT, GST, sales tax) for products before checkout.

Returns per-item details:
- `jurisdiction`, `taxType`, `taxRate`, `taxPercent`, `taxPrice`, and localized display amounts.

Send requests as one or more country/currency groups:
- U.S. groups: include `zip` at the **group level** to compute sales tax. If omitted, the response may return `taxRate: 0` and `taxPrice: 0`. ZIP is only supported at the group level.
- Pricing:


  - Virtual/non-catalog items: `pricing.price` is required.
  - Catalog items: if `pricing.price` (or `price`) is provided, it overrides the catalog price for the preview.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient, TaxGroup, TaxGroupItem, TaxGroupItemPricing
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.preview_tax(
    groups=[
        TaxGroup(
            country="US",
            currency="USD",
            zip="35006",
            items=[
                TaxGroupItem(
                    product="virtual-coaching",
                    pricing=TaxGroupItemPricing(
                        price=299,
                    ),
                )
            ],
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**groups:** `typing.List[TaxGroup]` — One or more country/currency groups to evaluate in a single call.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Page number for paginated results.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Maximum number of items across all groups to include per page.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Quotes
<details><summary><code>client.quotes.<a href="src/dfs/quotes/client.py#L42-L90">list</a>(...) -> ListAllQuotesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of your quotes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.quotes.list(
    created_email="jane.doe@example.com",
    only_quote_id=True,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**created_email:** `typing.Optional[str]` — Email address of the user who created the quote.
    
</dd>
</dl>

<dl>
<dd>

**only_quote_id:** `typing.Optional[bool]` — If set to `true`, only the quote ID is returned in the response.
    
</dd>
</dl>

<dl>
<dd>

**statuses:** `typing.Optional[typing.Union[ListQuotesRequestStatusesItem, typing.Sequence[ListQuotesRequestStatusesItem]]]` — Filter results by specific status values.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="src/dfs/quotes/client.py#L92-L214">create</a>(...) -> Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new quote with an open status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.quotes import CreateQuoteRequestItemsItem, CreateQuoteRequestRecipient, CreateQuoteRequestRecipientAddress

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.quotes.create(
    items=[
        CreateQuoteRequestItemsItem(
            product="add-on-subscription",
        )
    ],
    name="Name of the quote",
    recipient=CreateQuoteRequestRecipient(
        email="jane.doe@example.com",
        first="Jane",
        last="Doe",
    ),
    recipient_address=CreateQuoteRequestRecipientAddress(
        country="US",
        postal_code="12345",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**items:** `typing.List[CreateQuoteRequestItemsItem]` — Array of items included in the quote.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name or label associated with the quote.
    
</dd>
</dl>

<dl>
<dd>

**recipient:** `CreateQuoteRequestRecipient` — Recipient (contact) information for the quote.
    
</dd>
</dl>

<dl>
<dd>

**recipient_address:** `CreateQuoteRequestRecipientAddress` — Address of the quote recipient.
    
</dd>
</dl>

<dl>
<dd>

**coupon:** `typing.Optional[str]` — Coupon code applied to the quote, if any.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — Currency code used in the quote.
    
</dd>
</dl>

<dl>
<dd>

**expiration_date_days:** `typing.Optional[int]` — Number of days until the quote expires.
    
</dd>
</dl>

<dl>
<dd>

**fulfillment_term:** `typing.Optional[CreateQuoteRequestFulfillmentTerm]` — Defines when the quote is fulfilled (e.g., ON_PAYMENT).
    
</dd>
</dl>

<dl>
<dd>

**notes:** `typing.Optional[str]` — Additional notes for the quote.
    
</dd>
</dl>

<dl>
<dd>

**net_terms_days:** `typing.Optional[int]` — Number of days for net payment terms.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[CreateQuoteRequestTagsItem]]` — Array of tag objects attached to the quote.
    
</dd>
</dl>

<dl>
<dd>

**tax_id:** `typing.Optional[str]` — Tax ID associated with the quote, if any.
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Source from which the quote was generated (e.g., MANAGER).
    
</dd>
</dl>

<dl>
<dd>

**source_ip:** `typing.Optional[str]` — IP address from which the quote was created or updated.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="src/dfs/quotes/client.py#L216-L246">retrieve</a>(...) -> Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of an existing quote with the given `quote_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.quotes.retrieve(
    quote_id="AB1CD23EFG45H6IJKLMNOPQ78R9S",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quote_id:** `str` — A unique identifier for the quote.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="src/dfs/quotes/client.py#L248-L390">update</a>(...) -> Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates an existing quote with the given `quote_id` by setting the values of the request body passed. Any properties not provided will be left unchanged.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.quotes import UpdateQuoteRequestItemsItem, UpdateQuoteRequestRecipient, UpdateQuoteRequestRecipientAddress

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.quotes.update(
    quote_id="AB1CD23EFG45H6IJKLMNOPQ78R9S",
    currency="USD",
    expiration_date_days=30,
    fulfillment_term="ON_PAYMENT",
    items=[
        UpdateQuoteRequestItemsItem(
            product="add-on-subscription",
        )
    ],
    name="Name of the quote",
    recipient=UpdateQuoteRequestRecipient(
        email="jane.doe@example.com",
        first="Jane",
        last="Doe",
    ),
    recipient_address=UpdateQuoteRequestRecipientAddress(
        country="US",
        postal_code="12345",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quote_id:** `str` — A unique identifier for the quote.
    
</dd>
</dl>

<dl>
<dd>

**currency:** `str` — Currency code used in the quote.
    
</dd>
</dl>

<dl>
<dd>

**expiration_date_days:** `int` — Number of days until the quote expires.
    
</dd>
</dl>

<dl>
<dd>

**fulfillment_term:** `UpdateQuoteRequestFulfillmentTerm` — Defines when the quote is fulfilled (e.g., ON_PAYMENT).
    
</dd>
</dl>

<dl>
<dd>

**items:** `typing.List[UpdateQuoteRequestItemsItem]` 

Array of items included in the quote.
**Note:** `PUT /quotes/{quote_id}` replaces the entire `items` array. Resend each item's complete `attributes` object on every update, or any attributes not included will be removed.
    
</dd>
</dl>

<dl>
<dd>

**name:** `str` — The name or label associated with the quote.
    
</dd>
</dl>

<dl>
<dd>

**recipient:** `UpdateQuoteRequestRecipient` — Recipient (contact) information for the quote.
    
</dd>
</dl>

<dl>
<dd>

**recipient_address:** `UpdateQuoteRequestRecipientAddress` — Address of the quote recipient.
    
</dd>
</dl>

<dl>
<dd>

**coupon:** `typing.Optional[str]` — Coupon code applied to the quote, if any.
    
</dd>
</dl>

<dl>
<dd>

**notes:** `typing.Optional[str]` — Additional notes for the quote.
    
</dd>
</dl>

<dl>
<dd>

**net_terms_days:** `typing.Optional[int]` — Number of days for net payment terms.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[UpdateQuoteRequestStatus]` — Current status of the quote.
    
</dd>
</dl>

<dl>
<dd>

**tags:** `typing.Optional[typing.List[UpdateQuoteRequestTagsItem]]` — Array of tag objects attached to the quote.
    
</dd>
</dl>

<dl>
<dd>

**tax_id:** `typing.Optional[str]` — Tax ID associated with the quote, if any.
    
</dd>
</dl>

<dl>
<dd>

**source:** `typing.Optional[str]` — Source from which the quote was generated (e.g., MANAGER).
    
</dd>
</dl>

<dl>
<dd>

**source_ip:** `typing.Optional[str]` — IP address from which the quote was created or updated.
    
</dd>
</dl>

<dl>
<dd>

**invoice_id:** `typing.Optional[str]` — Identifier for the invoice associated with this quote, if any.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.quotes.<a href="src/dfs/quotes/client.py#L392-L422">cancel</a>(...) -> Quote</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels a quote with the given `quote_id` and sets the status to `CANCELED`. Once canceled, the quote link is no longer available.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.quotes.cancel(
    quote_id="AB1CD23EFG45H6IJKLMNOPQ78R9S",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**quote_id:** `str` — A unique identifier for the quote.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Returns
<details><summary><code>client.returns.<a href="src/dfs/returns/client.py#L31-L84">create</a>(...) -> PostReturnsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates an order return request for full, partial, or combined refunds and returns processing details for each requested return.

Use the **Examples** dropdown in the **Try It!** panel to select a request body:



  | Example           | Description                                                                                         |
  |-------------------|-----------------------------------------------------------------------------------------------------|
  | **Full return**   | Submits a full refund for the specified order, returning 100% of its value without item‑level details. |
  | **Partial return**| Issues a partial refund for the specified order, refunding only the listed items and amounts.       |
  | **Combined return**| Mixes modes: one order is fully refunded, while another gets a partial refund on specified items.  |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.returns import PostReturnsRequestReturnsItem

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.returns.create(
    returns=[
        PostReturnsRequestReturnsItem(
            order="abCdE1FGH2Hij3KLMnOpqR",
            reason="DUPLICATE_ORDER",
            note="As requested by customer",
            notification="ORIGINAL",
            refund_type="FULL",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**returns:** `typing.List[PostReturnsRequestReturnsItem]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.returns.<a href="src/dfs/returns/client.py#L86-L118">retrieve</a>(...) -> GetReturnsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of one or more returns.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.returns.retrieve(
    return_id="aBCDE12fGH3iJkL4mNOpqr",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**return_id:** `str` — Unique identifier to reference a specific return.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions
<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L66-L157">list</a>(...) -> GetAllSubscriptionsInstancesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all subscription IDs.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.list(
    account_id="abCdE1FGH2Hij3KLMnOpqR",
    begin=datetime.date.fromisoformat("2025-01-01"),
    end=datetime.date.fromisoformat("2025-12-31"),
    products="product-12345",
    page=1,
    limit=50,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**account_id:** `typing.Optional[str]` — Filter subscriptions by the associated account ID.
    
</dd>
</dl>

<dl>
<dd>

**begin:** `typing.Optional[datetime.date]` — Specify the beginning of a date range in yyyy-mm-dd format.
    
</dd>
</dl>

<dl>
<dd>

**end:** `typing.Optional[datetime.date]` — Specify the end of a date range in yyyy-mm-dd format.
    
</dd>
</dl>

<dl>
<dd>

**event:** `typing.Optional[ListSubscriptionsRequestEvent]` 

Specify the event type to filter results. Valid values include `canceled`, `charged`, `created`, `deactivated`, `trialended`, or `trialstarted`.

Must be used with the `begin` and `end` parameters.
    
</dd>
</dl>

<dl>
<dd>

**products:** `typing.Optional[str]` — Filter subscriptions by specific product IDs.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[ListSubscriptionsRequestScope]` — Specify the scope to filter by `test` or `live` subscriptions. If not provided, both live and test subscriptions are returned by default.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[ListSubscriptionsRequestStatus]` — Specify the subscription status to filter results. Valid values include `active`, `canceled`, `deactivated`, `overdue`, or `trial`.
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Specify the page number of results to retrieve. Defaults to 1 if not provided.
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Specify the maximum number of results per page. Defaults to 50 if not provided.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L159-L203">update</a>(...) -> UpdateSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates active subscriptions, including product changes, discounts, add-ons, renewal settings, and more.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.subscriptions import UpdateSubscriptionsRequestSubscriptionsItem

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.update(
    subscriptions=[
        UpdateSubscriptionsRequestSubscriptionsItem(
            subscription="aBCDE12fGH3iJkL4mNOpqr",
            product="new-monthly-subscription",
            quantity=1,
            coupons=[
                "coupon_code"
            ],
            prorate=True,
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscriptions:** `typing.List[UpdateSubscriptionsRequestSubscriptionsItem]` — List of subscription changes to apply.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L205-L304">estimate</a>(...) -> EstimateSubscriptionSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a preview of the estimated charges, credits, or refunds for a subscription before making any changes.

This endpoint returns a prorated estimate for only one subscription per request.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.subscriptions import EstimateSubscriptionsRequestPricing, EstimateSubscriptionsRequestPricingPrice, EstimateSubscriptionsRequestAddonsItem, EstimateSubscriptionsRequestAddonsItemPricing, EstimateSubscriptionsRequestAddonsItemPricingPrice

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.estimate(
    subscription="aBCDE12fGH3iJkL4mNOpqr",
    product="hulu",
    quantity=1,
    pricing=EstimateSubscriptionsRequestPricing(
        price=EstimateSubscriptionsRequestPricingPrice(
            usd=50,
            eur=45,
        ),
    ),
    addons=[
        EstimateSubscriptionsRequestAddonsItem(
            product="extra-storage",
            quantity=2,
            pricing=EstimateSubscriptionsRequestAddonsItemPricing(
                price=EstimateSubscriptionsRequestAddonsItemPricingPrice(
                    usd=5,
                    eur=4.5,
                ),
            ),
        )
    ],
    prorate=True,
    coupons=[
        "20AMOFF"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**product:** `typing.Optional[str]` — Product identifier for the subscription change.
    
</dd>
</dl>

<dl>
<dd>

**quantity:** `typing.Optional[int]` — Quantity of the product.
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `typing.Optional[EstimateSubscriptionsRequestPricing]` — Pricing details for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**addons:** `typing.Optional[typing.List[EstimateSubscriptionsRequestAddonsItem]]` — List of add-ons included in the subscription.
    
</dd>
</dl>

<dl>
<dd>

**prorate:** `typing.Optional[bool]` — Indicates whether the subscription change should be prorated.
    
</dd>
</dl>

<dl>
<dd>

**coupons:** `typing.Optional[typing.List[str]]` — Array of coupon codes to be applied to the subscription.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L306-L397">transfer</a>(...) -> TransferSubscriptionSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Transfers up to 20 subscriptions from a source account to a target account within the same `siteId`.



  - `sourceAccountId` and `targetAccountId` (if provided) must reference the same `siteId`.
  - A maximum of 20 subscriptions can be transferred per request.


In the “Try It!” panel, open the **EXAMPLES** dropdown to select a request example:



  | **Request example**             | **When to use it**                                                                                          |
  | ---------------------------- | ---------------------------------------------------------------------------------------------------------- |
  | New Account Transfer     | Create a new target account **and** transfer subscriptions in one call.                                     |
  | Existing Account Transfer | Transfer subscriptions to an **existing** target account.                                                  |
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.subscriptions import TransferSubscriptionsRequestTargetAccount, TransferSubscriptionsRequestTargetAccountAccount, TransferSubscriptionsRequestTargetAccountAccountAddress

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.transfer(
    initiated_by="first.last@domain.com",
    source_account_id="aAB0cdefGHiJkL0m8n8OpQ",
    target_account=TransferSubscriptionsRequestTargetAccount(
        email="first.last@domain.com",
        account=TransferSubscriptionsRequestTargetAccountAccount(
            first_name="First",
            last_name="Last",
            company="Company Name",
            phone="555-555-5555",
            language="en",
            address=TransferSubscriptionsRequestTargetAccountAccountAddress(
                line1="123 Main Street",
                city="Santa Barbara",
                region="US-CA",
                country="US",
                postal_code="93101",
            ),
        ),
    ),
    subscriptions=[
        "1abc2DE_FGhIjKLm3NoPQR",
        "12cDfgHIjKLmNOPqRs_tUV"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**initiated_by:** `str` — Email address of the user initiating the transfer.
    
</dd>
</dl>

<dl>
<dd>

**source_account_id:** `str` — Identifier of the account that currently owns the subscriptions to transfer.
    
</dd>
</dl>

<dl>
<dd>

**target_account:** `TransferSubscriptionsRequestTargetAccount` 
    
</dd>
</dl>

<dl>
<dd>

**subscriptions:** `typing.List[str]` — List of subscription IDs to be transferred.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L399-L483">retrieve</a>(...) -> GetASubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the details of a subscription with the given `subscription_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.retrieve(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
    account_id="abCdE1FGH2Hij3KLMnOpqR",
    begin=datetime.date.fromisoformat("2025-01-01"),
    end=datetime.date.fromisoformat("2025-12-31"),
    products="product-12345",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**account_id:** `typing.Optional[str]` — Filter subscriptions by the associated account ID.
    
</dd>
</dl>

<dl>
<dd>

**begin:** `typing.Optional[datetime.date]` — Specify the beginning of a date range in yyyy-mm-dd format.
    
</dd>
</dl>

<dl>
<dd>

**end:** `typing.Optional[datetime.date]` — Specify the end of a date range in yyyy-mm-dd format.
    
</dd>
</dl>

<dl>
<dd>

**event:** `typing.Optional[RetrieveSubscriptionsRequestEvent]` 

Specify the event type to filter results. Valid values include `canceled`, `charged`, `created`, `deactivated`, `trialended`, or `trialstarted`.
Must be used with the `begin` and `end` parameters.
    
</dd>
</dl>

<dl>
<dd>

**products:** `typing.Optional[str]` — Filter subscriptions by specific product IDs. Use commas to separate multiple values.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[RetrieveSubscriptionsRequestScope]` — Specify the scope to filter by `test` or `live` subscriptions. If not provided, both live and test subscriptions are returned by default.
    
</dd>
</dl>

<dl>
<dd>

**status:** `typing.Optional[RetrieveSubscriptionsRequestStatus]` — Specify the subscription status to filter results. Valid values include `active`, `canceled`, `deactivated`, `overdue`, or `trial`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L485-L529">cancel</a>(...) -> CancelSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Cancels an active subscription with the given `subscription_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.cancel(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**billing_period:** `typing.Optional[int]` 

Defines when the subscription cancellation should occur:

- **Default (End of billing period)**: `1` - Cancels the subscription at the end of the current billing period.
- **Immediate Cancellation**: `0` - Cancels the subscription immediately.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L531-L568">list_entries</a>(...) -> SubscriptionEntriesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an array of order objects associated with the given `subscription_id`.

Each order object provides detailed information about transactions related to the subscription, including:
- **Original Order**: The initial purchase associated with the subscription.
- **Rebills**: Recurring transactions for subscription renewals.
- **Prorations and Edits**: Transactions related to prorated adjustments or subscription changes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.list_entries(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L570-L616">rebill</a>(...) -> ChargeSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Charges a customer for their [managed subscription](https://developer.fastspring.com/docs/managed-subscriptions-and-usage-based-billing).

This API processes charges immediately and sends notifications to the customer. It is used for managed subscriptions that rely on seller actions for charges, reminders, and deactivation, with no internal subscription date tracking.

For large rebill volumes (e.g., January 1st annual renewals), we recommend to divide workloads into batches and call the endpoint sequentially, waiting for each batch to complete.Partial failures in a batch are detailed in the response for each subscription.

**Note:** Routine payment failures (e.g., insufficient funds, soft decline) are now returned with a `200` status instead of `400`. The per-subscription `result` field indicates whether that subscription succeeded or failed; see the `error` object for failure details. `400` is now reserved for requests that were rejected outright — a hard decline blocking retry until the payment method is updated, or a subscription that has exceeded its max retry limit.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.subscriptions import ChargeSubscriptionRequestSubscriptionsItem

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.rebill(
    subscriptions=[
        ChargeSubscriptionRequestSubscriptionsItem(
            subscription="subscription-id",
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscriptions:** `typing.List[ChargeSubscriptionRequestSubscriptionsItem]` — List of subscriptions to charge.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L618-L658">pause</a>(...) -> PauseSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Pauses a subscription with the given `subscription_id`.

The subscription pauses on the next billing cycle date and transitions to a "paused" status instead of charging the customer.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.pause(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
    pause_period_count=2,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**pause_period_count:** `int` — Number of periods the subscription should be paused.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L660-L694">resume</a>(...) -> ResumeSubscriptionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resumes a subscription that has been scheduled for a pause.

If you cancel an upcoming pause, FastSpring will immediately charge the customer and start a new billing cycle.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.resume(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L696-L736">convert</a>(...) -> ConvertExpiredTrialWithoutPaymentMethodResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a session that allows a buyer to reactivate a trial subscription and convert it to a paid subscription.

**Preconditions:**

- The subscription is a trial without any payment method added.
- The subscription was deactivated because the trial period ended without a payment method being added.
- The subscription conversion period is still active.
- Conversion is enabled for the subscription.
- The reactivation request is made within the allowed conversion period: Deactivation date + conversion days <= API call date.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.convert(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.<a href="src/dfs/subscriptions/client.py#L738-L783">list_history</a>(...) -> SubscriptionHistoryResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns an array of subscription plan change history entries, detailing what changed, when the change occurred, and how it was modified.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.list_history(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**scope:** `typing.Optional[ListHistorySubscriptionsRequestScope]` — Specify the item type to filter results. Valid values include `base_plan` and `add_on`.
    
</dd>
</dl>

<dl>
<dd>

**order:** `typing.Optional[ListHistorySubscriptionsRequestOrder]` — Specify the sort order of the results. Valid values include `increasing` and `decreasing`. The default value is `decreasing`.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Webhooks
<details><summary><code>client.webhooks.<a href="src/dfs/webhooks/client.py#L29-L77">update_key_secret</a>(...) -> UpdateKeySecretWebhooksResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Updates the HMAC secret for a webhook endpoint.


The HMAC secret is a key used to create an encrypted hash of the webhook payload, ensuring the integrity and authenticity of messages sent to your webhook URL.


Ensure your server can decrypt messages with the new HMAC key before
updating. Discard the old HMAC secret after the update is completed.


Visit our [Message Security](https://developer.fastspring.com/reference/message-security) section for more details on how to use this HMAC secret.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.webhooks.update_key_secret(
    url="https://example.com/webhook-endpoint",
    hmac_secret="newHmacSecret123456789",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**url:** `str` — The URL associated with the webhook endpoint.
    
</dd>
</dl>

<dl>
<dd>

**hmac_secret:** `str` — The new HMAC secret key for signing webhook payloads.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Coupons Codes
<details><summary><code>client.coupons.codes.<a href="src/dfs/coupons/codes/client.py#L27-L61">list</a>(...) -> CouponCodesResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all codes associated with a coupon.

**Note:** Use this endpoint to retrieve the full list of codes for
coupons with more than 1,000 codes. The `GET /coupons/{coupon_id}`
endpoint returns a maximum of 1,000 codes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.coupons.codes.list(
    coupon_id="summer-sale-2026",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coupon_id:** `str` — The unique path identifier for the coupon.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.coupons.codes.<a href="src/dfs/coupons/codes/client.py#L63-L99">delete</a>(...) -> DeleteCodesSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Permanently deletes all codes for a coupon.

**Warning:** After this operation, the coupon will have no active
codes and cannot be applied at checkout until new codes are added
via `POST /coupons/{coupon_id}`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.coupons.codes.delete(
    coupon_id="summer-sale-2026",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coupon_id:** `str` — The unique path identifier for the coupon.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1
<details><summary><code>client.data.v1.<a href="src/dfs/data/v1/client.py#L42-L225">generate_subscription_report</a>(...) -> GenerateSubscriptionReportV1Response</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a subscription report.

You can apply filters on date range, country name, product name, and product path. For each filtered variable, you can define the columns you want to include in your report and how to group results.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.data.v1 import GenerateSubscriptionReportRequestFilter
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.data.v1.generate_subscription_report(
    filter=GenerateSubscriptionReportRequestFilter(
        start_date=datetime.date.fromisoformat("2026-10-01"),
        end_date=datetime.date.fromisoformat("2026-10-31"),
    ),
    report_columns=[
        "product_path",
        "subscribers",
        "mrr"
    ],
    group_by=[
        "product_path"
    ],
    page_count=10,
    page_number=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**filter:** `GenerateSubscriptionReportRequestFilter` — Filtering criteria for the subscription report, including date ranges, product filters, country codes, and segments.
    
</dd>
</dl>

<dl>
<dd>

**report_columns:** `typing.List[str]` 

Columns to include in the subscription report:

| Column                     | Description                                                                                                     |
|----------------------------|-----------------------------------------------------------------------------------------------------------------|
| `activations`             | Number of activations in the selected period.                                                                    |
| `arr`                     | Cumulative Annual Run Rate until endDate.                                                                        |
| `average_mrr`             | Cumulative Average MRR until endDate.                                                                            |
| `buyer_email`             | Buyer’s email address.                                                                                           |
| `buyer_id`                | Unique ID for the buyer.                                                                                         |
| `cancellations`           | Number of cancellations in the selected period.                                                                  |
| `chargeback_true_false`   | `true` if the order was charged back, `false` if successful.                                                     |
| `churn_type`              | Churn type if canceled.                                                                                          |
| `company_id`              | Seller's unique ID.                                                                                              |
| `company_name`            | Seller's name.                                                                                                   |
| `country_iso`             | 2-letter ISO country code.                                                                                       |
| `country_name`            | English country name.                                                                                            |
| `coupon`                  | The coupon code used.                                                                                            |
| `customer_churn`          | Subscriber loss over prior 30 days / active customers 30 days ago.                                              |
| `discount`                | Discount amount.                                                                                                 |
| `driving_offer_type`      | e.g., cross-sell, upsell, bundle, addon, etc.                                                                    |
| `driving_product_path`    | Parent product path.                                                                                             |
| `lifetime_value`          | Average MRR / customer churn.                                                                                    |
| `mrr`                     | Cumulative Monthly Recurring Revenue until endDate.                                                               |
| `mrr_decrease`            | MRR decrease.                                                                                                    |
| `mrr_downgrade`           | MRR from downgrades in the selected period.                                                                      |
| `mrr_growth_rate`         | (current MRR - MRR 30 days ago) / (MRR 30 days ago).                                                              |
| `mrr_increase`            | MRR increase in the selected period.                                                                             |
| `mrr_paused`              | MRR from pauses in the selected period.                                                                          |
| `mrr_resumed`             | MRR from resumes in the selected period.                                                                         |
| `mrr_upgrade`             | MRR from upgrades in the selected period.                                                                        |
| `new_subscribers`         | Number of new subscribers in the selected period.                                                                |
| `occurred_date`           | Date of the subscription.                                                                                        |
| `order_id`                | Order ID.                                                                                                        |
| `product_display_name`    | Display name of the product.                                                                                     |
| `product_id`              | Internal product ID.                                                                                             |
| `product_name`            | Product name.                                                                                                    |
| `product_path`            | Primary key for the product.                                                                                     |
| `purchase_type`           | `first` or `recurring` (renewal).                                                                                |
| `return_true_false`       | `true` if returned, `false` otherwise.                                                                           |
| `revenue_churn`           | (MRR decrease) / (MRR 30 days ago).                                                                              |
| `segment`                 | Group label for a product/country set.                                                                           |
| `store_id`                | ID of the store.                                                                                                 |
| `store_name`              | Name of the store.                                                                                               |
| `subscriber_loss`         | Subscribers lost in the selected period.                                                                         |
| `subscribers`             | Cumulative subscribers until endDate.                                                                            |
| `subscription_id`         | Unique subscription identifier.                                                                                  |
| `subscription_period`     | Length of the subscription.                                                                                      |
| `subscription_period_end` | End date of the subscription period.                                                                             |
| `subscription_period_start` | Start date of the subscription period.                                                                         |
| `subscription_quantity`   | Subscription units from order creation.                                                                          |
| `subscription_start_date` | The subscription’s start date.                                                                                   |
| `subscription_status`     | The subscription status.                                                                                         |
| `subscription_true_false` | `true` if subscription product, `false` for a one-time product.                                                  |
| `subscriptions`           | Cumulative subscriptions until endDate.                                                                          |
| `sync_date`               | The last sync date for the data.                                                                                 |
| `transaction_currency`    | Currency of the order.                                                                                           |
| `transaction_date`        | Date of the order.                                                                                               |
| `transaction_day`         | Day-month of the transaction.                                                                                    |
| `transaction_month`       | Month of the transaction.                                                                                        |
| `transaction_time_utc`    | UTC time of the transaction.                                                                                     |
| `transaction_year`        | Year of the transaction.                                                                                         |
    
</dd>
</dl>

<dl>
<dd>

**group_by:** `typing.List[str]` 

Fields used to group or aggregate the data:

| Field                      | Description                                    |
|----------------------------|------------------------------------------------|
| `buyer_email`             | Buyer’s email address.                         |
| `buyer_id`                | Unique ID for the buyer’s orders.             |
| `company_id`              | The seller’s unique ID.                       |
| `company_name`            | The seller’s name.                            |
| `country_iso`             | 2-letter ISO country code.                    |
| `country_name`            | English name for the country.                 |
| `coupon`                  | The coupon code used.                         |
| `chargeback_true_false`   | `true` if order charged back, `false` if not. |
| `churn_type`              | Churn type when canceled.                     |
| `discount`                | The discount amount.                          |
| `driving_offer_type`      | e.g., cross-sell, upsell, addon, etc.         |
| `driving_product_path`    | The parent product path.                      |
| `occurred_date`           | The date of the subscription.                |
| `order_id`                | The order ID.                                 |
| `product_display_name`    | Display name of the product.                  |
| `product_id`              | Internal product ID.                          |
| `product_name`            | Product name.                                 |
| `product_path`            | Primary product path.                         |
| `purchase_type`           | `first` or `recurring` (renewal).            |
| `return_true_false`       | `true` if returned, `false` otherwise.        |
| `segment`                 | Groups products/countries with shared traits. |
| `store_id`                | The store’s ID.                               |
| `store_name`              | The store’s name.                             |
| `subscription_id`         | Unique subscription identifier.              |
| `subscription_period`     | The subscription length.                      |
| `subscription_period_end` | End date of the subscription period.          |
| `subscription_period_start`| Start date of the subscription period.       |
| `subscription_start_date` | The subscription start date.                  |
| `subscription_status`     | The subscription status.                      |
| `subscription_true_false` | `true` if subscription product, `false` if not.|
| `sync_date`               | Last sync date.                               |
| `transaction_currency`    | The currency of the order.                    |
| `transaction_date`        | The date of the order.                        |
| `transaction_day`         | Day-month of the subscription transaction.    |
| `transaction_month`       | Month of the transaction.                     |
| `transaction_year`        | Year of the transaction.                      |
    
</dd>
</dl>

<dl>
<dd>

**page_count:** `typing.Optional[int]` — Number of records to return per page.
    
</dd>
</dl>

<dl>
<dd>

**page_number:** `typing.Optional[int]` — Specifies the page number of results to be returned.
    
</dd>
</dl>

<dl>
<dd>

**async:** `typing.Optional[bool]` — Indicates if the report generation was requested asynchronously.
    
</dd>
</dl>

<dl>
<dd>

**notification_emails:** `typing.Optional[typing.List[str]]` — List of emails to notify upon job completion.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.data.v1.<a href="src/dfs/data/v1/client.py#L227-L410">generate_revenue_report</a>(...) -> GenerateRevenueReportV1Response</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Generates a revenue report.

You can apply filters on date range, country name, product name, and product path. For each filtered variable, you can define the columns you want to include in your report and how to group results.  
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.data.v1 import GenerateRevenueReportRequestFilter
import datetime

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.data.v1.generate_revenue_report(
    filter=GenerateRevenueReportRequestFilter(
        start_date=datetime.date.fromisoformat("2026-10-01"),
        end_date=datetime.date.fromisoformat("2026-10-31"),
    ),
    report_columns=[
        "Product_Path",
        "Income_in_USD"
    ],
    group_by=[
        "Product_Path"
    ],
    page_count=10,
    page_number=1,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**filter:** `GenerateRevenueReportRequestFilter` 
    
</dd>
</dl>

<dl>
<dd>

**report_columns:** `typing.List[str]` 

Columns to include in the revenue report:

| Column Name                     | Description                                                                                                                                                                                                                                                                                                                                                                                              |
|---------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Buyer_Email`                   | Email used by the buyer for the transaction(s)                                                                                                                                                                                                                                                                                                                                                          |
| `Buyer_ID`                      | Unique ID allocated to buyer in FastSpring's internal system                                                                                                                                                                                                                                                                                                                                             |
| `Chargeback_True_False`         | This is to identify if there was a chargeback on a given transaction. If the value is "True", there is a chargeback on the transaction and if the value is "False" there is no chargeback on the transaction.                                                                                                                                                                                                         |
| `Company_ID`                    | The company ID as used by businesses on FastSpring system. This is the ID used to access the app.fastspring.com and get to the landing page with all the stores(SITE_IDs) within a company.                                                                                                                                                                                                                     |
| `Company_Name`                  | Name of the business as registered with FastSpring                                                                                                                                                                                                                                                                                                                                                         |
| `Country_ISO`                   | 2 letter code that represent a country. This is used to capture the country in buyer's address                                                                                                                                                                                                                                                                                                               |
| `Country_Name`                  | Name of the country in buyer's address for a given transaction record                                                                                                                                                                                                                                                                                                                                       |
| `Coupon`                        | "Name of the coupon applied on a given transaction.<br>Example: As this field can be used to group the records, the reports with transaction grouped by COUPON along with INCOME can give insights into how much revenue each coupon is driving for the business."                                                                                                                                           |
| `Digital_Backup_Fulfillment_Fee`| If the business charges a fee for digital backup of the software from the buyer, this field has the amount in local currency of transaction.                                                                                                                                                                                                                                                                        |
| `Digital_Backup_Fulfillment_Fee_in_USD`| If the business charges a fee for digital backup of the product from the buyer, this field has the amount in USD.                                                                                                                                                                                                                                                                                |
| `Digital_Fulfillment_Fee`       | If the business charges a fee for fulfillment (usually applies to perpetual license products), this field has the amount in local currency.                                                                                                                                                                                                                                                              |
| `Digital_Fulfillment_Fee_in_USD`| If the business charges a fee for fulfillment (usually applies to perpetual license products), this field has the amount in USD.                                                                                                                                                                                                                                                                          |
| `Discount`                      | The name of the discount configured for the product(s) is stored in this field.                                                                                                                                                                                                                                                                                                                           |
| `Driving_Offer_Type`            | The type of offer that is associated with the parent product in an order is captured in this field. The exhaustive list of offer types is as follows:<br>cross-sell<br>upsell<br>options<br>bundle<br>configuration<br>one_time_fee<br>addon                                                                                                                                                                    |
| `Driving_Product_Path`          | The parent product with other products tagged in offers is captured here. The product path differs from the product name as the product path is used in the backend by FastSpring system to identify the products. But they both represent the same entity, the products in the catalog.                                                                                                                                      |
| `Fixed_Fee`                     | The fee FastSpring charges on a transaction in local currency.<br>Note: Use this field for account reconciliation purposes if the payout currency for a given transaction is a currency other than USD.                                                                                                                                                                                                             |
| `Fixed_Fee_in_USD`              | The fee FastSpring charges on a transaction in USD.<br>Note: Use this field for account reconciliation purposes if the payout currency for a given transaction is USD.                                                                                                                                                                                                                                    |
| `Income`                        | Revenue the business makes on a transaction before tax, including FastSpring Fee in local currency.<br>Note: Use this field for account reconciliation purposes if the payout currency for a given transaction is a currency other than USD.                                                                                                                                                                          |
| `Income_in_USD`                 | Revenue the business makes on a transaction before tax, including FastSpring Fee in USD.<br>Note: Use this field for account reconciliation purposes if the payout currency for a given transaction is USD.                                                                                                                                                                                                 |
| `Item_ID`                       | Unique ID for item(s) in a given order. In a B2B context, there could be large volumes of products within an order and this can help in identifying an item in such large orders.                                                                                                                                                                                                                           |
| `Order_ID`                      | Unique ID for a given transaction. Order and transaction are used interchangeably here and any unique order or transaction can be identified using Order_ID.                                                                                                                                                                                                                                              |
| `Physical_Backup_Fulfillment_Fee`| If the business charges a fee for the physical fulfillment of a product (usually CD/Drive with perpetual license software), the fee amount in local currency is reported here.                                                                                                                                                                                                                                |
| `Physical_Backup_Fulfillment_Fee_in_USD`| If the business charges a fee for physical fulfillment of a product (usually CD/Drive with perpetual license software), the fee amount in USD is reported here.                                                                                                                                                                                                                                           |
| `Product_Display_Name`          | The product name displayed to the customers on the checkout page.                                                                                                                                                                                                                                                                                                                                    |
| `Product_ID`                    | Unique ID for a product.                                                                                                                                                                                                                                                                                                                                                                      |
| `Product_Name`                  | The product name.                                                                                                                                                                                                                                                                                                                                                                            |
| `Product_Path`                  | The primary key for the product.                                                                                                                                                                                                                                                                                                                                                                |
| `Purchase_Type`                 | For subscriptions, this field can differentiate between first bill vs recurring bill, meaning when a customer pays for the first time, it is tagged "First" in this field. From the next payment for rest of the subscription's active lifetime, this will be "Recurring" as the customer is paying for the subscription service at fixed intervals (monthly, quarterly etc.).                                 |
| `Return_Fee`                    | If a purchase has been returned and there is a fee for returning the product, it will be captured in this field in the local currency of the transaction. This is a transaction-level fee.                                                                                                                                                                                                             |
| `Return_Fee_in_USD`             | If a purchase has been returned and there is a fee for returning the product, it will be captured in this field in USD. This is a transaction-level fee.                                                                                                                                                                                                                                             |
| `Return_True_False`             | This field can be used to know if a transaction has been returned or not. For transactions where the item(s) are returned, this field will have a "True" value and if the transaction did not have problems and went through successfully, this will have a "False".                                                                                                                                                          |
| `Segment`                       | If transactions pass value for reserved Key in Order tag (JSON Key value pair passed in session) FS_Segmentation (Not case sensitive), the data can be grouped.<br>Eg: Order tag with Key: Value in order tag with _FS_Segmentation: B2B can be used to group all the other fields for just B2B segment.                                                                                                                     |
| `Store_Chargeback_Fee`          | If a transaction was charged back, there is a chargeback fee applied to the transaction. This field captures the value of the chargeback fee on a given transaction. This is a fixed fee charged on a chargeback transaction irrespective of the value of the order.                                                                                                                                               |
| `Store_ID`                      | A unique identifier associated with a store within a company. If a business has multiple stores for different purposes (For example, a store for B2C business vs another store for B2B business), this can be used to filter all the transactions for a specific store.                                                                                                                                          |
| `Store_Name`                    | In the hierarchy, a company can have multiple stores under it. This field stores the Store name. The usual purpose of this hierarchy is to separate the categories of business within a company. For example, a business may want to have a separate store for B2C business vs B2B business.                                                                                                                    |
| `Subscription_Period`           | For a subscription product, the length of the subscription is captured in this field. Conventionally many subscriptions have "1 Month", "1 year", "On Demand" etc.                                                                                                                                                                                                                                   |
| `Subscription_Period_End`       | The subscription has recurring payment events so there is a start date and an end date to each payment cycle. This field captures the end date of a subscription cycle. At the end of the cycle, the customer is due to make the payment for using the software for the next period.                                                                                                                                   |
| `Subscription_Period_Start`     | The subscription has recurring payment events so there is a start date and an end date to each payment cycle. This field captures the start date of a subscription cycle. At the beginning of the cycle, the customer has paid for using the software until the end of the subscription period.                                                                                                                    |
| `Subscription_Start_Date`       | The date on which a given subscription started                                                                                                                                                                                                                                                                                                                                                    |
| `Subscription_Status`           | The status of subscription captures what phase in a subscription lifecycle a given subscription is. Below is the exhaustive list of possible values for Subscription status:<br><br>Active (Subscription is active meaning the customer can access the software and is willing to pay for subscription service for the upcoming billing cycle)<br><br>Canceled (The customer has clicked on the Cancel button and the customer does not want to pay for the software from the upcoming billing cycle)<br><br>Canceled Nonpayment (The customer has not voluntarily canceled the subscription. However the system was not able to charge the customer, AKA Involuntary churn resulting from payment decline for a variety of reasons)<br><br>Undefined (For managed subscriptions, the billing dates are not defined. As these subscriptions are billed based on the configuration on the seller's end, the status is not defined on FastSpring system. Classic use case being usage-based pricing where the customer has to pay not based on the subscription period but based on usage of the software)<br><br>Completed (For Subscriptions that have ended) |
| `Subscription_True_False`       | This field helps to identify if a product is a subscription product with recurring billing or a one-time purchase perpetual license product. If the field has a "True" value, the product is a subscription product and if the value is "False" then the product is a one-time purchase product.                                                                                                                                       |
| `Tax`                           | Tax on the transaction in local currency                                                                                                                                                                                                                                                                                                                                                        |
| `Tax_Fee`                       | FastSpring Fee on the tax for a given transaction in local currency                                                                                                                                                                                                                                                                                                                              |
| `Tax_Fee_in_USD`                | FastSpring Fee on the tax for a given transaction in USD                                                                                                                                                                                                                                                                                                                                         |
| `Tax_in_USD`                    | Tax on the transaction in USD                                                                                                                                                                                                                                                                                                                                                                  |
| `Transaction_Amount`            | Revenue on a transaction excluding FastSpring fee and Tax in local currency                                                                                                                                                                                                                                                                                                                      |
| `Transaction_Amount_in_USD`     | Revenue on a transaction excluding FastSpring fee and Tax in USD                                                                                                                                                                                                                                                                                                                                 |
| `Transaction_Currency`          | Currency in which the transaction occurred. This field can be relevant for reconciliation if the business receives a payout from FastSpring in more than one currency.                                                                                                                                                                                                                                  |
| `Transaction_Date`              | The date stamp on which the transaction occurred                                                                                                                                                                                                                                                                                                                                                  |
| `Transaction_Day`               | Day-month of the subscription transaction                                                                                                                                                                                                                                                                                                                                                        |
| `Transaction_Fee`               | FastSpring fee on the given transaction in local currency                                                                                                                                                                                                                                                                                                                                         |
| `Transaction_Fee_in_USD`        | FastSpring fee on the given transaction in USD                                                                                                                                                                                                                                                                                                                                                    |
| `Transaction_Item_Count`        | Number of items in a given order/transaction. Order and transaction are used interchangeably here and any unique order or transaction can be identified using Order_ID                                                                                                                                                                                                                           |
| `Transaction_Month`             | The month in which the transaction occurred. The values in the field are in YYYY-MM format and capture the year and month.                                                                                                                                                                                                                                                                      |
| `Transaction_Rate`              | The percentage of revenue that FastSpring charges the business is captured at a line item level. This can be used to reconcile the FastSpring fee charged at the line item level.                                                                                                                                                                                                                 |
| `Transaction_Time_UTC`          | Timestamp of when the transaction occurred in UTC timezone                                                                                                                                                                                                                                                                                                                                       |
| `Transaction_Year`              | The year of the transaction (YYYY)                                                                                                                                                                                                                                                                                                                                                             |
| `Grand_Total_In_USD`            | The grand total of the whole order in USD                                                                                                                                                                                                                                                                                                                                                       |
| `syncDate`                      | When reading new data, the last read date.<br>This field can be used to sync up your DB with FastSpring’s data APIs                                                                                                                                                                                                                                                                               |
| `countryISO`                    | The country code in 2 letter ISO format                                                                                                                                                                                                                                                                                                                                                          |
| `Product_Count`                 | The number of unique Product_IDs purchased within a given order. For example, if an order has 10 products in total with 5 units of Product_A and 5 units of Product_B, the value in this field will be 2 because there were 2 unique products in the order.                                                                                                                                                      |
| `Product_Units`                 | The number of products purchased in a given order. Following the above example, where an order has 10 products in total with 5 units of Product_A and 5 units of Product_B, this field will have a value of 10, because the total number of units irrespective of products was 10.                                                                                                                            |
    
</dd>
</dl>

<dl>
<dd>

**group_by:** `typing.List[str]` 

Fields used to group or aggregate the data:

| Field                    | Description                                                                                                                                                                                                                                                                                                             |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Buyer_Email`            | Email used by the buyer for the transaction(s)                                                                                                                                                                                                                                                                                                                                                          |
| `Buyer_ID`               | Unique ID allocated to buyer in FastSpring's internal system                                                                                                                                                                                                                                                                                                                                             |
| `Chargeback_True_False`  | This is to identify if there was a chargeback on a given transaction. If the value is "True", there is a chargeback on the transaction and if the value is "False" there is no chargeback on the transaction.                                                                                                                                                                                                         |
| `Company_ID`             | The company ID as used by businesses on FastSpring system. This is the ID used to access the app.fastspring.com and get to the landing page with all the stores(SITE_IDs) within a company.                                                                                                                                                                                                                     |
| `Company_Name`           | Name of the business as registered with FastSpring                                                                                                                                                                                                                                                                                                                                                         |
| `Country_ISO`            | 2 letter code that represent a country. This is used to capture the country in buyer's address                                                                                                                                                                                                                                                                                                               |
| `Country_Name`           | Name of the country in buyer's address for a given transaction record                                                                                                                                                                                                                                                                                                                                       |
| `Coupon`                 | "Name of the coupon applied on a given transaction.<br>Example: As this field can be used to group the records, the reports with transaction grouped by COUPON along with INCOME can give insights into how much revenue each coupon is driving for the business."                                                                                                                                           |
| `Discount`               | The discount amount.                                                                                                                                                                                                                                                                                                      |
| `Driving_Offer_Type`     | The type of offer that is associated with the parent product in an order is captured in this field. The exhaustive list of offer types is as follows:<br>cross-sell<br>upsell<br>options<br>bundle<br>configuration<br>one_time_fee<br>addon                                                                                                                                                                    |
| `Driving_Product_Path`   | The parent product with other products tagged in offers is captured here. The product path differs from the product name as the product path is used in the backend by FastSpring system to identify the products. But they both represent the same entity, the products in the catalog.                                                                                                                                      |
| `End_Date`               | The end date of a transaction or subscription.                                                                                                                                                                                                                                                                             |
| `Item_ID`                | Unique ID for item(s) in a given order. In a B2B context, there could be large volumes of products within an order and this can help in identifying an item in such large orders.                                                                                                                                                                                                                           |
| `Order_ID`               | Unique ID for a given transaction. Order and transaction are used interchangeably here and any unique order or transaction can be identified using Order_ID.                                                                                                                                                                                                                                              |
| `Product_Display_Name`   | The product name displayed to the customers on the checkout page.                                                                                                                                                                                                                                                                                                                                    |
| `Product_ID`             | Unique ID for a product.                                                                                                                                                                                                                                                                                                                                                                      |
| `Product_Name`           | The product name.                                                                                                                                                                                                                                                                                                                                                                            |
| `Product_Path`           | The primary key for the product.                                                                                                                                                                                                                                                                                                                                                                |
| `Purchase_Type`          | For subscriptions, this field can differentiate between first bill vs recurring bill, meaning when a customer pays for the first time, it is tagged "First" in this field. From the next payment for rest of the subscription's active lifetime, this will be "Recurring" as the customer is paying for the subscription service at fixed intervals (monthly, quarterly etc.).                                 |
| `Return_True_False`      | This field can be used to know if a transaction has been returned or not. For transactions where the item(s) are returned, this field will have a "True" value and if the transaction did not have problems and went through successfully, this will have a "False".                                                                                                                                                          |
| `Segment`                | If transactions pass value for reserved Key in Order tag (JSON Key value pair passed in session) FS_Segmentation (Not case sensitive), the data can be grouped.<br>Eg: Order tag with Key: Value in order tag with _FS_Segmentation: B2B can be used to group all the other fields for just B2B segment.                                                                                                                     |
| `Start_Date`             | The start date of a transaction or subscription.                                                                                                                                                                                                                                                                          |
| `Store_ID`               | A unique identifier associated with a store within a company. If a business has multiple stores for different purposes (For example, a store for B2C business vs another store for B2B business), this can be used to filter all the transactions for a specific store.                                                                                                                                          |
| `Store_Name`             | In the hierarchy, a company can have multiple stores under it. This field stores the Store name. The usual purpose of this hierarchy is to separate the categories of business within a company. For example, a business may want to have a separate store for B2C business vs B2B business.                                                                                                                    |
| `Subscription_Period`    | The subscription length.                                                                                                                                                                                                                                                                                                  |
| `Subscription_Status`    | The subscription status.                                                                                                                                                                                                                                                                                                  |
| `Subscription_True_False`| `true` if subscription product, `false` if not.                                                                                                                                                                                                                                                                           |
| `Transaction_Currency`   | The currency of the order.                                                                                                                                                                                                                                                                                                 |
| `Transaction_Date`       | The date of the order.                                                                                                                                                                                                                                                                                                     |
| `Transaction_Day`        | Day-month of the subscription transaction.                                                                                                                                                                                                                                                                                                                                                        |
| `Transaction_Month`      | Month of the transaction.                                                                                                                                                                                                                                                                                                 |
| `Transaction_Year`       | Year of the transaction.                                                                                                                                                                                                                                                                                                  |
    
</dd>
</dl>

<dl>
<dd>

**page_count:** `typing.Optional[int]` — Number of records to return per page.
    
</dd>
</dl>

<dl>
<dd>

**page_number:** `typing.Optional[int]` — Specifies the page number of results to be returned.
    
</dd>
</dl>

<dl>
<dd>

**async:** `typing.Optional[bool]` — Indicates if the report generation was requested asynchronously.
    
</dd>
</dl>

<dl>
<dd>

**notification_emails:** `typing.Optional[typing.List[str]]` — List of emails to notify upon job completion.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1 Jobs
<details><summary><code>client.data.v1.jobs.<a href="src/dfs/data/v1/jobs/client.py#L27-L52">list</a>() -> GetJobsResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a list of all jobs and their status.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.data.v1.jobs.list()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.data.v1.jobs.<a href="src/dfs/data/v1/jobs/client.py#L54-L84">retrieve</a>(...) -> GetJobIdResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns the details of an existing job with the given `job_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.data.v1.jobs.retrieve(
    job_id="JOBABCDEFGHIJKLMNOPQRS1TUVWX",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `str` — A unique identifier for the job.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1 Util
<details><summary><code>client.data.v1.util.<a href="src/dfs/data/v1/util/client.py#L25-L50">reset_cache</a>() -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Resets the cache for data service endpoints.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.data.v1.util.reset_cache()

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Data V1 Downloads
<details><summary><code>client.data.v1.downloads.<a href="src/dfs/data/v1/downloads/client.py#L25-L55">retrieve</a>(...) -> str</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Downloads a report with the given `job_id`.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.data.v1.downloads.retrieve(
    job_id="job_id",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**job_id:** `str` — A unique identifier for the job.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products Offers
<details><summary><code>client.products.offers.<a href="src/dfs/products/offers/client.py#L34-L73">retrieve</a>(...) -> GetAllOffersforProductByOfferTypeSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves product offers based on a specific `product_path` and offer type.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.offers.retrieve(
    product_path="basic-laptop",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_path:** `str` — Unique identifier to reference a specific product, also known as the product path ID.
    
</dd>
</dl>

<dl>
<dd>

**type:** `typing.Optional[RetrieveOffersRequestType]` — A specific type of offer available for the product.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.offers.<a href="src/dfs/products/offers/client.py#L75-L155">create_or_update</a>(...) -> ProductOffersResponses</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates product offers or updates existing product offers.

You can configure product offers to enhance the customer shopping experience by suggesting complementary or alternative products.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.products.offers import CreateorupdateProductOffersRequestProductsItem, CreateorupdateProductOffersRequestProductsItemOffersItem, CreateorupdateProductOffersRequestProductsItemOffersItemDisplay

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.offers.create_or_update(
    product_path="premium-laptop",
    products=[
        CreateorupdateProductOffersRequestProductsItem(
            product="premium-keyboard",
            offers=[
                CreateorupdateProductOffersRequestProductsItemOffersItem(
                    type="cross-sell",
                    display=CreateorupdateProductOffersRequestProductsItemOffersItemDisplay(
                        en="Discover our complementary products to maximize your results.",
                    ),
                    items=[
                        "wireless-mouse",
                        "keyboard-cover"
                    ],
                ),
                CreateorupdateProductOffersRequestProductsItemOffersItem(
                    type="addon",
                    display=CreateorupdateProductOffersRequestProductsItemOffersItemDisplay(
                        en="Enhance your experience with additional features.",
                    ),
                    items=[
                        "extra-storage"
                    ],
                ),
                CreateorupdateProductOffersRequestProductsItemOffersItem(
                    type="upsell",
                    display=CreateorupdateProductOffersRequestProductsItemOffersItemDisplay(
                        en="Upgrade to the premium version for more features.",
                    ),
                    items=[
                        "premium-laptop"
                    ],
                ),
                CreateorupdateProductOffersRequestProductsItemOffersItem(
                    type="downsell",
                    display=CreateorupdateProductOffersRequestProductsItemOffersItemDisplay(
                        en="Switch to a more affordable version of the product.",
                    ),
                    items=[
                        "basic-laptop"
                    ],
                )
            ],
        )
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_path:** `str` — Unique identifier to reference a specific product, also known as the product path ID.
    
</dd>
</dl>

<dl>
<dd>

**products:** `typing.Optional[typing.List[CreateorupdateProductOffersRequestProductsItem]]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Products Price
<details><summary><code>client.products.price.<a href="src/dfs/products/price/client.py#L27-L77">list</a>(...) -> GetAllProductPriceSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns all prices for all products, including product discount details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.price.list(
    country="US",
    currency="USD",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**country:** `typing.Optional[str]` — The country for which the product price is being requested. This helps filter pricing based on the country's specific pricing rules or regional offers (e.g., "US", "DE").
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — The currency in which the product price should be displayed. This allows the system to return the price in a specific currency (e.g., "USD", "EUR").
    
</dd>
</dl>

<dl>
<dd>

**limit:** `typing.Optional[int]` — Limits the number of objects returned per page (default limit is 50).
    
</dd>
</dl>

<dl>
<dd>

**page:** `typing.Optional[int]` — Specifies the page number of results to be returned; used together with limit to control pagination.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.products.price.<a href="src/dfs/products/price/client.py#L79-L126">retrieve</a>(...) -> GetProductPriceSuccessResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves prices for a specific product with the given `product_path`, including product discount details.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.products.price.retrieve(
    product_path="basic-laptop",
    country="US",
    currency="USD",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**product_path:** `str` — Unique identifier to reference a specific product, also known as the product path ID.
    
</dd>
</dl>

<dl>
<dd>

**country:** `typing.Optional[str]` — The country for which the product price is being requested. This helps filter pricing based on the country's specific pricing rules or regional offers (e.g., "US", "DE").
    
</dd>
</dl>

<dl>
<dd>

**currency:** `typing.Optional[str]` — The currency in which the product price should be displayed. This allows the system to return the price in a specific currency (e.g., "USD", "EUR").
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions Coterm
<details><summary><code>client.subscriptions.coterm.<a href="src/dfs/subscriptions/coterm/client.py#L36-L79">create</a>(...) -> CoTermCreateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new co-term group for eligible subscriptions under the same account.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.subscriptions.coterm import CreateCoTermGroupRequestCoTermGroup

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.coterm.create(
    account_id="Mn7Op8Qr9St0Uv1Wx2Yz3A",
    co_term_group=CreateCoTermGroupRequestCoTermGroup(),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**account_id:** `str` — The ID of the account the subscriptions belong to.
    
</dd>
</dl>

<dl>
<dd>

**co_term_group:** `CreateCoTermGroupRequestCoTermGroup` — Container for the group details.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="src/dfs/subscriptions/coterm/client.py#L81-L113">retrieve</a>(...) -> CoTermDetailResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves details for a specific co-term group using its ID.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.coterm.retrieve(
    coterm_group_id="X_yZ1a2Bc3De4Fg5Hi6JkL",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coterm_group_id:** `str` — Unique identifier for the co-term group.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="src/dfs/subscriptions/coterm/client.py#L115-L182">update</a>(...) -> CoTermUpdateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Add or remove subscriptions from an existing co-term group.

Use the `action` parameter to specify "ADD" or "REMOVE".
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.coterm.update(
    coterm_group_id="X_yZ1a2Bc3De4Fg5Hi6JkL",
    action="ADD",
    subscriptions=[
        "Fg2Hi3Jk4Lm5No6Pq7Rs8T"
    ],
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coterm_group_id:** `str` — Unique identifier for the co-term group.
    
</dd>
</dl>

<dl>
<dd>

**action:** `UpdateCoTermGroupRequestAction` — The operation to perform on the group.
    
</dd>
</dl>

<dl>
<dd>

**subscriptions:** `typing.List[str]` — List of Subscription IDs to add or remove.
    
</dd>
</dl>

<dl>
<dd>

**display_name:** `typing.Optional[str]` — Optional new name for the group.
    
</dd>
</dl>

<dl>
<dd>

**preview:** `typing.Optional[bool]` — If true, returns an estimate without executing changes.
    
</dd>
</dl>

<dl>
<dd>

**prorate:** `typing.Optional[bool]` — If true, executes changes immediately with proration.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="src/dfs/subscriptions/coterm/client.py#L184-L218">delete</a>(...) -> CoTermDeleteResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Dissolves the co-term group. 

Subscriptions are ungrouped and their status is set to "Opted Out". This does not cancel the subscriptions, only the grouping.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.coterm.delete(
    coterm_group_id="X_yZ1a2Bc3De4Fg5Hi6JkL",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coterm_group_id:** `str` — Unique identifier for the co-term group.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="src/dfs/subscriptions/coterm/client.py#L220-L252">estimate</a>(...) -> CoTermEstimateResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Calculates proration, tax, and next charge amounts for a co-term group without executing the changes.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.coterm.estimate(
    coterm_group_id="X_yZ1a2Bc3De4Fg5Hi6JkL",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coterm_group_id:** `str` — Unique identifier for the co-term group.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.coterm.<a href="src/dfs/subscriptions/coterm/client.py#L254-L288">execute</a>(...) -> CoTermExecutionResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Finalizes the co-term group and applies billing changes.

This operation generates an Order ID and returns the new aligned billing period dates for the group.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.coterm.execute(
    coterm_group_id="X_yZ1a2Bc3De4Fg5Hi6JkL",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**coterm_group_id:** `str` — Unique identifier for the co-term group.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions ProformaInvoice
<details><summary><code>client.subscriptions.proforma_invoice.<a href="src/dfs/subscriptions/proforma_invoice/client.py#L33-L104">create</a>(...) -> ProformaCreateInvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates a new proforma invoice that reflects changes you want to make to a subscription.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.proforma_invoice.create(
    subscription="1abc2DE_FGhIjKLm3NoPQR",
    product="subscription1monthly",
    prorate=False,
    quantity=2,
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**product:** `str` — The product identifier.
    
</dd>
</dl>

<dl>
<dd>

**prorate:** `bool` 

Indicates whether the invoice should account for proration.

If you set prorate to `false`, FastSpring generates a proforma invoice that reflects changes that will take effect at the next renewal date.

If you set prorate to `true`, FastSpring generates a proforma invoice that reflects changes that will take effect immediately.

Note: Prorated invoices are only valid for one day, as the amount adjusts daily based on the remaining time until the next renewal.
    
</dd>
</dl>

<dl>
<dd>

**quantity:** `int` — The new quantity for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**language:** `typing.Optional[CreateProformaInvoiceRequestLanguage]` — The language code for the response.
    
</dd>
</dl>

<dl>
<dd>

**pricing:** `typing.Optional[CreateProformaInvoiceRequestPricing]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.proforma_invoice.<a href="src/dfs/subscriptions/proforma_invoice/client.py#L106-L147">retrieve</a>(...) -> ProformaInvoiceResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves a proforma invoice for the given `subscription_id`.

The invoice FastSpring returns provides an estimate of charges for the upcoming billing period, without taking into account any proposed changes to the plan.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.proforma_invoice.retrieve(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier for the subscription.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[RetrieveProformaInvoiceRequestLang]` — Specify the language for the proforma invoice content. If not provided, defaults to the subscription's language or 'en'.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions CancelSurvey
<details><summary><code>client.subscriptions.cancel_survey.<a href="src/dfs/subscriptions/cancel_survey/client.py#L34-L76">retrieve</a>(...) -> RetrieveCancelSurveyResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Retrieves the cancel survey state for a specific `subscriptionId`.
- If the subscription is **active**, returns the full list of cancel reasons for display.

- If the subscription is **already canceled**, returns the selected reason, feedback, and language used during cancellation.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.cancel_survey.retrieve(
    subscription_id="1abc2DE_FGhIjKLm3NoPQR",
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription_id:** `str` — Unique identifier of the subscription.
    
</dd>
</dl>

<dl>
<dd>

**lang:** `typing.Optional[RetrieveCancelSurveyRequestLang]` — Language code for localization.
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

## Subscriptions CancelSurvey Response
<details><summary><code>client.subscriptions.cancel_survey.response.<a href="src/dfs/subscriptions/cancel_survey/response/client.py#L34-L82">create</a>(...) -> CreateResponseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Creates or updates a cancel survey for a subscription.

Either `reasonId` or `reasonName` can be provided, but `reasonId` takes precedence. 
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
from dfs.subscriptions.cancel_survey.response import CreateResponseRequestCancelSurvey

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.cancel_survey.response.create(
    subscription="aBCDE12fGH3iJkL4mNOpqr",
    cancel_survey=CreateResponseRequestCancelSurvey(
        reason_id="1",
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**subscription:** `str` — Unique ID of the subscription for which the survey is submitted.
    
</dd>
</dl>

<dl>
<dd>

**cancel_survey:** `CreateResponseRequestCancelSurvey` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

<details><summary><code>client.subscriptions.cancel_survey.response.<a href="src/dfs/subscriptions/cancel_survey/response/client.py#L84-L158">query</a>(...) -> QueryResponseResponse</code></summary>
<dl>
<dd>

#### 📝 Description

<dl>
<dd>

<dl>
<dd>

Returns a paginated list of cancel survey responses submitted within a specific date range.

Results can be filtered by `startDate`, `endDate`, and optionally by `productPath`.

Supports sorting by `creationTime` or `reasonId`, in ascending or descending order.
</dd>
</dl>
</dd>
</dl>

#### 🔌 Usage

<dl>
<dd>

<dl>
<dd>

```python
from dfs import DFSClient
from dfs.environment import DFSClientEnvironment
import datetime
from dfs.subscriptions.cancel_survey.response import QueryResponseRequestPagination

client = DFSClient(
    username="<username>",
    password="<password>",
    environment=DFSClientEnvironment.PRODUCTION,
)

client.subscriptions.cancel_survey.response.query(
    start_date=datetime.datetime.fromisoformat("2025-01-01T00:00:00+00:00"),
    end_date=datetime.datetime.fromisoformat("2026-01-31T23:59:59+00:00"),
    pagination=QueryResponseRequestPagination(
        limit=30,
        offset=0,
    ),
)

```
</dd>
</dl>
</dd>
</dl>

#### ⚙️ Parameters

<dl>
<dd>

<dl>
<dd>

**start_date:** `datetime.datetime` — Start of the query window (ISO 8601 format).
    
</dd>
</dl>

<dl>
<dd>

**end_date:** `datetime.datetime` — End of the query window (ISO 8601 format).
    
</dd>
</dl>

<dl>
<dd>

**pagination:** `QueryResponseRequestPagination` 
    
</dd>
</dl>

<dl>
<dd>

**product_path:** `typing.Optional[str]` — Optional filter to limit results to a specific product.
    
</dd>
</dl>

<dl>
<dd>

**sorting:** `typing.Optional[QueryResponseRequestSorting]` 
    
</dd>
</dl>

<dl>
<dd>

**request_options:** `typing.Optional[RequestOptions]` — Request-specific configuration.
    
</dd>
</dl>
</dd>
</dl>


</dd>
</dl>
</details>

