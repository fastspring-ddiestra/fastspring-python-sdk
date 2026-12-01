## 2.0.0 - 2026-12-01
### Breaking Changes
* **`CancelSurveyReasonsResponse`, `CancelSurveyRecordedResponse`, and `RetrieveCancelSurveyResponse`** — removed and consolidated into `CancelSurveyResponse` (and nested `CancelSurveyResponseSubscription`/`CancelSurveyResponseSubscriptionProduct`) in `dfs.types`; update all imports and type annotations to use `CancelSurveyResponse`.
* **`CreateProductsResponse`, `UpdateProductsResponse`, and their `*ProductsItem` variants** — removed; replace with the unified `CreateOrUpdateProductsResponse` and `CreateOrUpdateProductsResponseProductsItem`, now imported from `dfs.types` (previously `dfs.products.types`).
* **`TaxResultItemSuccess`, `TaxResultItemErrorError`, and `TaxResultItemsItem`** — removed and consolidated into `TaxResultItem`; the nested error object is replaced by a plain `message: str` field on `TaxResultItemError`.
### Added
* **`CancelSurveyResponse`** — new top-level type in `dfs.types` that unifies active-subscription cancel reasons and already-canceled survey records in a single model.
* **`error` field** — added to `AddCodesSuccessResponse`, `DeleteCodesSuccessResponse`, and `DeleteCouponSuccessResponse` to surface soft-error details when `result` is `"error"` on an HTTP 200 response.

