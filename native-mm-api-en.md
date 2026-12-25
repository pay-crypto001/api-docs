# Native MM API Documentation

* [Native API](#Native-API)
* [API Specifications](#API-Specifications)
* [MM](#MM)
     * [Asset code list](#asset-code-list)
     * [Query customer asset](#query-customer-asset)
     * [Deposit asset](#deposit-asset)
     * [Query exchange rate](#query-exchange-rate)
     * [Sell receiver list](#sell-receiver-list)
     * [Sell crypto](#sell-crypto)
     * [Whitelist address list](#whitelist-address-list)
     * [Buy crypto](#buy-crypto)
     * [Exchange history](#exchange-history)
     * [Exchange order (Deprecated)](#exchange-order-deprecated)
     * [Apply for virtual account - Basic information](#apply-for-virtual-account---basic-information)
        * [Individual](#basic-information-individual)
        * [Corporate](#basic-information-corporate)
     * [Apply for virtual account - Financial declaration](#apply-for-virtual-account---financial-declaration)
        * [Individual](#financial-declaration-individual)
        * [Corporate](#financial-declaration-corporate)
     * [Apply for virtual account - Virtual Asset Client Questionnaire](#apply-for-virtual-account---virtual-asset-client-questionnaire)
        * [Individual](#client-questionnaire-individual)
        * [Corporate](#client-questionnaire-corporate)
     * [Query virtual account list](#query-virtual-account-list)
* [Webhook](#Webhook)
     * [Event delivery and acknowledgement](#event-delivery-and-acknowledgement)
     * [Deposit status event](#deposit-status-event)
     * [Exchange status event](#exchange-status-event)
     * [Virtual account status event](#virtual-account-status-event)
     * [Test push events](#Test-push-events)
* [Error Codes](#error-codes)



## Native API


Welcome to the Native API documentation. This document is aimed at Native MM business.


> It is recommended to test in the sandbox environment before using the production environment.

Dashboard :

* Test environment dashboard (restricted by IP whitelist): https://mm-sandbox.native.financial/
* Production environment dashboard (restricted by IP whitelist): https://mm.native.financial/

API :

* Test environment: https://mmapi-sandbox.native.financial/
* Production environment: https://mmapi.native.financial/

> **Scope note** — Configuration features such as API key management, whitelist (withdrawal) addresses, sell receivers (payees) and Webhook settings are created and managed in the **Dashboard**; the Open API only provides read-only list queries for them ([Sell receiver list](#sell-receiver-list), [Whitelist address list](#whitelist-address-list)) so that you can obtain the `receive_id` for sell orders and the receiving `address` for buy orders. The Open API covers: asset code list, balance/asset query, deposit (corporate top-up), exchange rate query, sell, buy, receiver/whitelist list query, and history query.

## API Specifications

- API requests use `HMAC` authentication.

- **Pagination** - Query record lists are all divided into pages. Pagination parameters: `page_num` represents the page number (starting from `1`), `page_size` represents the size of each page. The response uniformly returns `total` and `records`.

- **Country** - Two digit country codes, refer to `ISO 3166-1 alpha-2` standards.

- **Time** - Time-range request parameters (`former_time`, `latter_time`) and the `tx_time` response field are `UNIX` timestamps in **milliseconds**. Date-time response fields (`created_at`, `updated_at`, `create_time`, `update_time`) are returned as ISO-8601 UTC strings (e.g. `2026-01-15T08:03:20.000+00:00`).

- **Amount** - All amounts in API requests and responses are of the `string` data type in order to avoid precision loss.

- All the requests that have a `body` but don't explicitly define a format are of `JSON` type, `Content-Type: application/json`.

- The query interval of all query interfaces must be **less than one month**.

- API response format standard-

  | Parameter  |  Type  |                               Description                               |
  | :----: | :----: | :---------------------------------------------------------------------: |
  |  code  |  int   |               Error code. `0`: Normal, non-`0`: Abnormal                |
  |  msg   | string | `SUCCESS` indicates success, error code indicates and describes failure |
  | result | object |                                 Result                                  |

### HMAC Authentication

The institution first needs to apply for the API `key` and API `secret` that will be used when accessing the API (created and managed in the Dashboard).

| Term                   | Description                                                                                                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| User ID                | User ID is used to indicate the developer account, is used as the user ID                                                                                                                |
| API key and API secret | Multiple API key + API secret maintained under a User ID, API key is linked with an application, multiple applications are allowed, each application can apply for API access privileges |

#### Client side implementation process:

1. Compose the data that needs to be signed, including-
   - UNIX timestamp, unit being `milliseconds`: the `request` time stamp
   - Request method: `HTTP` method
   - Request API key： API Key
   - Complete request path, including the `URL` parameters: request URI
   - If there is a request `body`, the post conversion `string` of the `body` also needs to be added: string representation of the request payload
2. Client side generates the signature using `HMAC_SHA256` based on the data and API secret
3. Set the Authorization header based on the fixed sequence, i.e. the key is `Authorization`, and the value is: Railone:ApiKey:request time stamp:signature (linked using colon)
4. If the server side sets a password when creating the API key and secret, then an Access-Passphrase header needs to be set, i.e., the `key` is `Access-Passphrase`, and the `value` is the password.
5. Client side sends the data, Authorization header, and the Access-Passphrase header (in case there is a fourth step) to the server side, i.e., the final http header sent is as follows:
   - Authorization：Railone:ApiKey:request timestamp:signature
   - Access-Passphrase：Your API Secret passphrase

#### How to build the request body string to be signed:

The parameter names of the request body need to be based on the respective `ASCII` values, pair key and value using `=`, and connect multiple key-value pairs using `&` to form a string.

Here is an example `body`-

```json
{
  "from": "354245345",
  "amount": 190,
  "to": "dfgdfg"
}
```

The payload is converted to-

```text
amount=190&from=354245345&to=dfgdfg
```

#### Code Implementation and Examples:

For illustrative sample code, please refer to [https://github.com/paycrypto-com/paycrypto-sdk-java](https://github.com/paycrypto-com/paycrypto-sdk-java)


## MM

### Asset code list

Lists all assets supported by the MM business.

```text
url：/api/v1/mm/customer/asset/list
method：GET
```

- Response:

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": [
        {
            "network": "Ethereum",
            "asset_type": "CRYPTO",
            "asset_code": "USDT",
            "uni_asset_code": "USDT_ERC20"
        },
        {
            "network": "Tron",
            "asset_type": "CRYPTO",
            "asset_code": "USDT",
            "uni_asset_code": "USDT_TRC20"
        },
        {
            "network": "GL BANK Name",
            "asset_type": "FIAT",
            "asset_code": "USD",
            "uni_asset_code": "USD_GLBANK"
        }
    ]
}
```

| Parameter |  Type  | Description |
| :--------: | :----: | :---------- |
| network | String | Network / bank name of the asset |
| asset_type | String | `CRYPTO` or `FIAT` |
| asset_code | String | Asset code, e.g. `USDT`, `USD` |
| uni_asset_code | String | Unified asset code, e.g. `USDT_ERC20`, `USDT_TRC20`, `USD_GLBANK` |


### Query customer asset

Query the asset balances of the customer.

```text
url：/api/v1/mm/customer/asset
method：GET
```

- Request：

| Parameter |  Type  | Requirement | Description |
| :--------: | :----: | :---------: | :---------- |
| currency | String | Optional | Display currency of `total_balance`, default `USD` |

- Response:

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": {
        "cust_asset_info_list": [
            {
                "network": "Ethereum",
                "asset_type": "CRYPTO",
                "asset_code": "USDT",
                "uni_asset_code": "USDT_ERC20",
                "account_no": "0xa28B0Ac939FC6BaAaDC79a94f425345C60463417",
                "address": "0xa28B0Ac939FC6BaAaDC79a94f425345C60463417",
                "total_balance": "90",
                "available_balance": "90",
                "frozen_balance": "0",
                "status": 1
            },
            {
                "network": "Tron",
                "asset_type": "CRYPTO",
                "asset_code": "USDT",
                "uni_asset_code": "USDT_TRC20",
                "account_no": "TQn2MYFvDxzHDiLRFsjAXbphfux53RGTFA",
                "address": "TQn2MYFvDxzHDiLRFsjAXbphfux53RGTFA",
                "total_balance": "10",
                "available_balance": "10",
                "frozen_balance": "0",
                "status": 1
            },
            {
                "network": "GL BANK Name",
                "asset_type": "FIAT",
                "asset_code": "USD",
                "uni_asset_code": "USD_GLBANK",
                "account_no": "704637748842995188",
                "address": "704637748842995188",
                "total_balance": "10000",
                "available_balance": "10000",
                "frozen_balance": "0",
                "status": 1
            }
        ],
        "sum_asset_list": [
            {
                "asset_code": "USDT",
                "total_balance": "100",
                "available_balance": "100",
                "frozen_balance": "0"
            },
            {
                "asset_code": "USD",
                "total_balance": "10000",
                "available_balance": "10000",
                "frozen_balance": "0"
            }
        ],
        "total_balance": "10100",
        "total_balance_currency": "USD"
    }
}
```

| Parameter |  Type  | Description |
| :--------: | :----: | :---------- |
| cust_asset_info_list | Array | Per-asset balance detail list |
| sum_asset_list | Array | Balances aggregated by asset code |
| total_balance | String | Total balance converted to `total_balance_currency` |
| total_balance_currency | String | Display currency of `total_balance` |


### Deposit asset

Corporate top-up. After transferring crypto to your deposit address (shown in the Dashboard / asset query), submit the on-chain `tx_hash` through this endpoint. The balance is credited after on-chain verification.

```text
url：/api/v1/mm/customer/asset/deposit
method：POST
```

- Request:

|  Parameter  | Type  | Requirement | Description |
| :---------: | :---: | :---------: | :---------- |
| uni_asset_code | String | Required | Unified asset code. Supported: `USDT_TRC20`, `USDT_ERC20`, `USDC_ERC20` |
| tx_hash | String | Required | On-chain transaction hash. The `to` address of the transaction must be your deposit address; a hash can only be declared once |

- Response:

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": true
}
```

- Webhook: a successful response only confirms that the declaration was accepted. Listen for the [Deposit status event](#deposit-status-event) (`deposit-status`) to learn whether the balance was credited or the deposit failed. You can also poll [Exchange history](#exchange-history) with `type=deposit`.


### Query exchange rate

Query the exchange rate calculated from the advertiser (quote) configured for your account: **`exchange_rate = 1 - fee_rate`**, where `fee_rate` is the trade fee rate of the matched advertiser (sell quotes for crypto → fiat, buy quotes for fiat → crypto), including the market-price-covered adjustment when configured. If no advertiser matches the requested asset pair, an empty list is returned.

```text
url：/api/v1/mm/customer/asset/exchange-rate
method：GET
```

- Request：

| Parameter |  Type  | Requirement | Description |
| :--------: | :----: | :---------: | :---------- |
| from_asset | String | Optional | From asset. Crypto must be a uni asset code such as `USDT_ERC20`, `USDT_TRC20`, `USDC_ERC20` (the `USDT-ERC20` hyphen form is also accepted); fiat uses its currency code, e.g. `USD`. When `from_asset` is crypto, sell quotes (crypto → fiat) are matched; when it is fiat, buy quotes (fiat → crypto) are matched |
| to_asset | String | Optional | To asset, same format rules as `from_asset`. If both are provided, one must be fiat and the other crypto; if both are empty, the rates of all quotes configured for your account are returned |

- Response：

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": [
        {
            "from_asset": "USDT_ERC20",
            "to_asset": "USD",
            "exchange_rate": "0.997"
        },
        {
            "from_asset": "USD",
            "to_asset": "USDT_ERC20",
            "exchange_rate": "0.997"
        }
    ]
}
```

| Parameter |  Type  | Description |
| :--------: | :----: | :---------- |
| from_asset | String | From asset (uni asset code for crypto, e.g. `USDT_ERC20`) |
| to_asset | String | To asset (uni asset code for crypto, e.g. `USDT_ERC20`) |
| exchange_rate | String | `1 - fee_rate` of the matched advertiser quote. The final executed rate/fee of a sell/buy order is determined by the matched quote and fee configuration at order time |


### Sell receiver list

List the sell receivers (payees) of your account. Receivers are created and approved in the Dashboard; use the returned `bank_acct_id` as the `receive_id` of [Sell crypto](#sell-crypto).

```text
url：/api/v1/mm/customer/asset/exchange/sell/receiver
method：GET
```

- Request：

| Parameter |  Type  | Requirement | Description |
| :--------: | :----: | :---------: | :---------- |
| page_num | int | Optional | Page number, default `1` |
| page_size | int | Optional | Page size, default `10` |
| currency | String | Optional | Filter by supported receive currency, e.g. `USD` (also matches receivers supporting multiple comma-separated currencies) |
| status | int | Optional | Filter by review status: `0` reviewing, `1` approved (usable for sell), `2` rejected, `3` to be modified, `4` incomplete |

- Response：

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": {
        "page_num": 1,
        "page_size": 10,
        "total": 1,
        "pages": 1,
        "records": [
            {
                "bank_acct_id": "20118001",
                "label": "USD payee",
                "account_type": "enterprise",
                "bank_name": "GL BANK",
                "bank_account": "704637748842995188",
                "swift_code": "GLDBSGSG",
                "currency": "USD",
                "status": 1,
                "create_time": "2026-01-15T08:03:20.000+00:00",
                "update_time": "2026-01-15T08:03:20.000+00:00"
            }
        ]
    }
}
```

| Parameter |  Type  | Description |
| :--------: | :----: | :---------- |
| bank_acct_id | String | Receiver id returned by the bank. Pass it as `receive_id` when placing a sell order |
| label | String | Receiver nickname |
| account_type | String | `individual` or `enterprise` |
| bank_name | String | Bank name |
| bank_account | String | Bank account / IBAN |
| swift_code | String | SWIFT code |
| currency | String | Supported receive currencies, may be comma-separated (e.g. `USD,EUR`) |
| status | int | Review status. Only `1` (approved) receivers can be used in sell orders |
| create_time | String | Creation time, ISO-8601 (UTC) |
| update_time | String | Last update time, ISO-8601 (UTC) |


### Sell crypto

Sell crypto and receive fiat (crypto → fiat). The fiat is paid out to your **receiver (payee)** which must be configured and approved in the Dashboard beforehand.

```text
url：/api/v1/mm/customer/asset/exchange/sell
method：POST
```

- Request:

|  Parameter  | Type  | Requirement | Description |
| :---------: | :---: | :---------: | :---------- |
| from_uni_asset_code | String | Required | Crypto to sell, e.g. `USDT_TRC20`, `USDT_ERC20` |
| to_asset | String | Required | Fiat to receive, e.g. `USD` |
| crypto_amount | String | Required | Amount of crypto to sell |
| receive_id | Long | Optional | `bank_acct_id` of an approved receiver (payee), obtained via [Sell receiver list](#sell-receiver-list) (receivers are configured and approved in the Dashboard). If omitted, the approved receiver matching `to_asset` is used; if several match, the request fails and you must specify one |
| source_of_fund | String | Required | Source of funds declaration |
| purpose_of_trans | String | Required | Purpose of transaction declaration |
| remark | String | Optional | Order remark |

- Request example:

```json
{
    "from_uni_asset_code": "USDT_TRC20",
    "to_asset": "USD",
    "crypto_amount": "1000",
    "source_of_fund": "Business Revenue",
    "purpose_of_trans": "Settlement",
    "remark": "October settlement"
}
```

- Response:

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": {
        "tx_id": "2011710781042962432",
        "from_uni_asset_code": "USDT_TRC20",
        "from_amount": "1000",
        "to_uni_asset_code": "USD",
        "to_amount": "997",
        "transaction_type": "sell",
        "fee": "3",
        "status": "INIT",
        "created_at": "2026-01-15T08:03:20.000+00:00",
        "updated_at": "2026-01-15T08:03:20.000+00:00"
    }
}
```

- Amount and fee: the fee is deducted from the crypto amount (`to_amount = crypto_amount − fee`, converted at the executed rate). The order is created with status `INIT` and is settled after platform review.
- Webhook: listen for the [Exchange status event](#exchange-status-event) (`exchange-status`) and match it by `tx_id`. The event reports the terminal `SUCCESS` or `FAILED` status; you can also poll [Exchange history](#exchange-history).


### Whitelist address list

List the whitelist (withdrawal) addresses of your account. Whitelist addresses are created and approved in the Dashboard; use the returned `address` as the receiving `address` of [Buy crypto](#buy-crypto).

```text
url：/api/v1/mm/customer/asset/exchange/buy/whitelist-address
method：GET
```

- Request：

| Parameter |  Type  | Requirement | Description |
| :--------: | :----: | :---------: | :---------- |
| page_num | int | Optional | Page number, default `1` |
| page_size | int | Optional | Page size, default `10` |
| uni_asset_code | String | Optional | Filter by crypto, e.g. `USDT_TRC20` |
| status | int | Optional | Filter by status. `1` = enabled (usable for buy) |

- Response：

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": {
        "page_num": 1,
        "page_size": 10,
        "total": 1,
        "pages": 1,
        "records": [
            {
                "id": 101,
                "uni_asset_code": "USDT_TRC20",
                "chain": "Tron",
                "address": "TQn2MYFvDxzHDiLRFsjAXbphfux53RGTFA",
                "address_name": "main tron address",
                "status": 1,
                "create_time": "2026-01-15T08:03:20.000+00:00",
                "update_time": "2026-01-15T08:03:20.000+00:00"
            }
        ]
    }
}
```

| Parameter |  Type  | Description |
| :--------: | :----: | :---------- |
| id | int | Whitelist address record id |
| uni_asset_code | String | Uni asset code, e.g. `USDT_TRC20` |
| chain | String | Chain name, e.g. `Ethereum`, `Tron` |
| address | String | Whitelist address. Pass it as `address` when placing a buy order |
| address_name | String | Address label |
| status | int | Only `1` (enabled) addresses can be used in buy orders |
| create_time | String | Creation time, ISO-8601 (UTC) |
| update_time | String | Last update time, ISO-8601 (UTC) |


### Buy crypto

Buy crypto with fiat (fiat → crypto), by **spend amount**: you specify the total fiat amount to spend, the fee is deducted **from within** the spend amount, and the crypto you receive is `(spend_amount − fee) / rate`. The crypto is sent to your **whitelist address** which must be configured and approved in the Dashboard beforehand. For orders paid by bank transfer, upload the payment receipt in the Dashboard after placing the order.

```text
url：/api/v1/mm/customer/asset/exchange/buy
method：POST
```

- Request:

|  Parameter  | Type  | Requirement | Description |
| :---------: | :---: | :---------: | :---------- |
| from_asset | String | Required | Fiat to spend, e.g. `USD` |
| to_uni_asset_code | String | Required | Crypto to receive, e.g. `USDT_TRC20`, `USDT_ERC20` |
| spend_amount | String | Required | Total fiat amount to spend (**fee included**) |
| address | String | Optional | Receiving crypto address. Must be an approved whitelist address of your account, obtained via [Whitelist address list](#whitelist-address-list) (whitelist addresses are configured and approved in the Dashboard). If omitted and exactly one approved whitelist address exists for the crypto, it is used; otherwise the request fails and you must specify one |
| source_of_fund | String | Required | Source of funds declaration |
| purpose_of_trans | String | Required | Purpose of transaction declaration |
| remark | String | Optional | Order remark |

- Request example:

```json
{
    "from_asset": "USD",
    "to_uni_asset_code": "USDT_TRC20",
    "spend_amount": "10000",
    "source_of_fund": "Business Revenue",
    "purpose_of_trans": "Settlement"
}
```

- Response:

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": {
        "tx_id": "2011710781042962433",
        "from_uni_asset_code": "USD",
        "from_amount": "10000",
        "to_uni_asset_code": "USDT_TRC20",
        "to_amount": "9970",
        "transaction_type": "buy",
        "fee": "30",
        "status": "INIT",
        "created_at": "2026-01-15T08:03:20.000+00:00",
        "updated_at": "2026-01-15T08:03:20.000+00:00"
    }
}
```

- Webhook: `INIT` in the response means that the order is awaiting processing. Listen for the [Exchange status event](#exchange-status-event) (`exchange-status`) and match it by `tx_id` to receive the final `SUCCESS` or `FAILED` result. You can also poll [Exchange history](#exchange-history).

> Note: the legacy endpoint `POST /api/v1/mm/customer/asset/exchange/order` (crypto-amount based) is deprecated. New integrations must use `/exchange/buy` (spend based) and `/exchange/sell`.


### Exchange history

Query deposit / sell / buy history records.

```text
url：/api/v1/mm/customer/asset/exchange/history
method：GET
```

- Request：

| Parameter |  Type  | Requirement | Description |
| :--------: | :----: | :---------: | :---------- |
| page_num | int | Optional | Page number, default `1` |
| page_size | int | Optional | Page size, default `20` |
| type | String | Optional | Record type: `deposit`, `sell`, `buy`. Empty = all types |
| former_time | long | Optional | Time period upper limit, `UNIX` timestamp, unit: `milliseconds` |
| latter_time | long | Optional | Time period lower limit, `UNIX` timestamp, unit: `milliseconds` |

- Response：

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": {
        "page_num": 1,
        "page_size": 10,
        "total": 1,
        "pages": 1,
        "records": [
            {
                "order_no": "2011710781042962432",
                "chain": "Tron",
                "coin_type": "USDT",
                "address": "TQn2MYFvDxzHDiLRFsjAXbphfux53RGTFA",
                "from": "TQn2MYFvDxzHDiLRFsjAXbphfux53RGTFA",
                "to": "704637748842995188",
                "tx_hash": "",
                "tx_time": "1768464200000",
                "amount": "1000",
                "remark": "",
                "before_balance": "0",
                "after_balance": "0",
                "create_time": "2026-01-15T08:03:20.000+00:00",
                "update_time": "2026-01-15T08:03:20.000+00:00",
                "tx_status": 0,
                "trade_type": 0,
                "record_type": "out"
            }
        ]
    }
}
```

| Parameter |  Type  | Description |
| :--------: | :----: | :---------- |
| order_no | String | Order number (`tx_id` of the sell/buy order; deposit orders use their deposit reference) |
| record_type | String | `deposit`: deposit record; `out`: sell order; `in`: buy order |
| trade_type | int | `0`: sell, `1`: buy (only for sell/buy records) |
| tx_status | int | Order status. Sell/buy: `0` submitted (pending platform review), `1` success, `2` paying out, `4` failed. Deposit: on-chain credit status |
| amount | String | Crypto amount of the record |
| tx_time | String | Last status-change time, `UNIX` timestamp in `milliseconds` |
| create_time | String | Creation time, ISO-8601 (UTC) |
| update_time | String | Last update time, ISO-8601 (UTC) |


### Exchange order (Deprecated)

> ⚠️ **Deprecated** — kept for backward compatibility only. This endpoint mixes sell and buy in one request and infers the direction from the asset categories (crypto → fiat = sell, fiat → crypto = buy). New integrations must use [Sell crypto](#sell-crypto) and [Buy crypto](#buy-crypto) instead.

```text
url：/api/v1/mm/customer/asset/exchange/order
method：POST
```

|  Parameter  | Type  | Requirement | Description |
| :---------: | :---: | :---------: | :---------- |
| from_uni_asset_code | String | Required | Asset to pay, e.g. `USDT_TRC20` (sell) or `USD` (buy) |
| to_uni_asset_code | String | Required | Asset to receive, e.g. `USD` (sell) or `USDT_ERC20` (buy) |
| crypto_amount | String | Required | Crypto amount |
| source_of_fund | String | Required | Source of funds declaration |
| purpose_of_trans | String | Required | Purpose of transaction declaration |

- Response: same structure as [Sell crypto](#sell-crypto).
- Webhook: uses the same [Exchange status event](#exchange-status-event) (`exchange-status`) as the sell and buy endpoints. Match the result by `tx_id` and use `transaction_type` to determine the actual direction.




### Apply for virtual account - Basic information

Step 1 of the three-step virtual account application flow. Basic information is provided per applicant type:

| Applicant type | Endpoint | Content |
| --- | --- | --- |
| Individual | `POST /api/v1/mm/va/apply/basic/individual` | BASIC INFORMATION of the individual + identity/address documents |
| Corporate | `POST /api/v1/mm/va/apply/basic/corporate` | BASIC INFORMATION of the company + business documents |

- The applicant type is determined by the endpoint you call. All three steps of the same currency must use endpoints of the same applicant type.
- **Step order**: submit basic information first, then the financial declaration, and finally the virtual asset client questionnaire. Calling a later step before its prerequisite returns an error. All three steps upsert the same application record of (customer, `currency`).
- **update**: calling a step again overwrites that step's data of the existing application. Only applications in status `0`-PENDING_REVIEW, `2`-REJECTED or `3`-CREATE_FAILED can be re-submitted (a successful re-submission returns the status to `0`-PENDING_REVIEW); an approved (`1`-APPROVED) application is locked and any re-submission returns an error.
- This API only creates/updates a **local application record**; the platform ops team reviews the application after all three steps are submitted, and the virtual account is created at the upstream bank after approval. Use `GET /api/v1/mm/va/list` to poll the review result and the assigned account number.

#### Basic information (Individual)

```text
url：/api/v1/mm/va/apply/basic/individual
method：POST
```

|  Parameter  | Type  | Whether Required |                        Description                         |
| :---------: | :---: | :--------------: | :-------------------------------------------------------- |
| currency  |  String  |    Required     | Virtual account currency, e.g. `USD`     |
| mail  |  String  |    Optional     | Contact email. Defaults to the registered email of the authenticated customer    |
| first_name  |  String  |    Required     | First name of the individual    |
| middle_name  |  String  |    Optional     | Middle name    |
| last_name  |  String  |    Required     | Last name of the individual    |
| date  |  String  |    Required     | Date of birth, format `ddMMyyyy`    |
| nationality  |  String  |    Required     | Nationality, 3-letter country code    |
| contact_number  |  String  |    Required     | Contact number: country code + phone number, e.g. `+6591234567`    |
| occupation  |  String  |    Required     | Occupation    |
| id_type  |  String  |    Required     | `P`-Passport, `N`-National ID    |
| id_number  |  String  |    Required     | ID number    |
| address_line1  |  String  |    Required     | Residential address line 1, e.g. `123 Main Street`    |
| address_line2  |  String  |    Optional     | Address line 2, e.g. unit number    |
| city  |  String  |    Required     | City    |
| country  |  String  |    Required     | Country of residence, 3-letter country code    |
| state_province  |  String  |    Optional     | State / Province    |
| postal_code  |  String  |    Optional     | Postal code (if applicable)    |
| documents  |  Array[Object]  |    Required     | Identity/address documents, see [documents item](#documents-item). Individual required: `PROOF_OF_IDENTITY` + `PROOF_OF_RESIDENTIAL_ADDRESS`    |


- Request example (individual):

```json
{
    "currency": "USD",
    "mail": "customer@example.com",
    "first_name": "John",
    "middle_name": "Michael",
    "last_name": "Doe",
    "date": "01011990",
    "nationality": "SGP",
    "contact_number": "+6591234567",
    "occupation": "Software Engineer",
    "id_type": "P",
    "id_number": "E1234567A",
    "address_line1": "1 Raffles Place",
    "address_line2": "#20-61",
    "city": "Singapore",
    "country": "SGP",
    "state_province": "Central Region",
    "postal_code": "048616",
    "documents": [
        {
            "doc_type": "PROOF_OF_IDENTITY",
            "file_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
        },
        {
            "doc_type": "PROOF_OF_RESIDENTIAL_ADDRESS",
            "file_base64": "data:image/png;base64,iVBORw0KGgo..."
        }
    ]
}
```

#### Basic information (Corporate)

```text
url：/api/v1/mm/va/apply/basic/corporate
method：POST
```

|  Parameter  | Type  | Whether Required |                        Description                         |
| :---------: | :---: | :--------------: | :-------------------------------------------------------- |
| currency  |  String  |    Required     | Virtual account currency, e.g. `USD`     |
| mail  |  String  |    Optional     | Contact email (**please provide a corporate email**). Defaults to the registered email of the authenticated customer    |
| full_name  |  String  |    Required     | Registered company name    |
| id_number  |  String  |    Required     | Business registration number    |
| business_nature  |  String  |    Required     | Business nature    |
| country  |  String  |    Required     | Country of incorporation, 3-letter country code    |
| date  |  String  |    Required     | Date of incorporation, format `ddMMyyyy`    |
| first_name  |  String  |    Required     | First name of the contact person    |
| middle_name  |  String  |    Optional     | Middle name of the contact person    |
| last_name  |  String  |    Required     | Last name of the contact person    |
| contact_number  |  String  |    Required     | Contact number: country code + phone number, e.g. `+6562345678`    |
| address_line1  |  String  |    Required     | Registered address line 1, e.g. `123 Main Street` (provide unit number if any)    |
| address_line2  |  String  |    Optional     | Registered address line 2, e.g. unit number    |
| city  |  String  |    Required     | Registered address city    |
| state_province  |  String  |    Optional     | Registered address state / province    |
| postal_code  |  String  |    Optional     | Registered address postal code    |
| principal_address_line1  |  String  |    Required     | Principal place of business address line 1 (provide unit number if any)    |
| principal_address_line2  |  String  |    Optional     | Principal place of business address line 2    |
| principal_city  |  String  |    Required     | Principal place of business city    |
| principal_country  |  String  |    Required     | Principal place of business country, 3-letter country code    |
| principal_state_province  |  String  |    Optional     | Principal place of business state/province    |
| principal_postal_code  |  String  |    Optional     | Principal place of business postal code    |
| documents  |  Array[Object]  |    Required     | Business documents, see [documents item](#documents-item). Corporate required: `CERTIFICATE_OF_INCORPORATION` + (`ANNUAL_RETURNS_FILING` or `CERTIFICATE_OF_INCUMBENCY`)    |


- Request example (corporate):

```json
{
    "currency": "USD",
    "mail": "finance@acme.com",
    "full_name": "ACME Trading Pte. Ltd.",
    "id_number": "201506789K",
    "business_nature": "International trade",
    "country": "SGP",
    "date": "15032015",
    "first_name": "Jane",
    "last_name": "Smith",
    "contact_number": "+6562345678",
    "address_line1": "10 Anson Road",
    "address_line2": "#15-02",
    "city": "Singapore",
    "state_province": "Central Region",
    "postal_code": "079903",
    "principal_address_line1": "10 Anson Road",
    "principal_address_line2": "#15-02",
    "principal_city": "Singapore",
    "principal_country": "SGP",
    "principal_state_province": "Central Region",
    "principal_postal_code": "079903",
    "documents": [
        {
            "doc_type": "CERTIFICATE_OF_INCORPORATION",
            "file_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
        },
        {
            "doc_type": "ANNUAL_RETURNS_FILING",
            "file_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
        }
    ]
}
```

#### `documents` item

|  Parameter  | Type  | Whether Required |                        Description                         |
| :---------: | :---: | :--------------: | :-------------------------------------------------------- |
| doc_type  |  String  |    Required     | `PROOF_OF_IDENTITY` / `PROOF_OF_RESIDENTIAL_ADDRESS` / `CERTIFICATE_OF_INCORPORATION` / `ANNUAL_RETURNS_FILING` / `CERTIFICATE_OF_INCUMBENCY` / `SOURCE_OF_FUNDS_PROOF` / `SOURCE_OF_WEALTH_PROOF` / `OTHER`    |
| file_base64  |  String  |    Condition when `file_url` is blank     | File content as a base64 data string, e.g. `data:image/jpeg;base64,/9j/4AAQ...`. Formats: `jpg` / `jpeg` / `png` / `bmp`, max `4MB` per file. The server uploads it to S3 and stores only the generated file URL    |
| file_url  |  String  |    Condition when `file_base64` is blank     | Already-uploaded file URL (used as-is)    |


Document requirements per applicant type (basic information step; source of funds/wealth proofs belong to the financial declaration step):

|  Applicant type  |  Required documents  |
| :-----------: | :------------------- |
| `individual`  | `PROOF_OF_IDENTITY` + `PROOF_OF_RESIDENTIAL_ADDRESS`    |
| `corporate`  | `CERTIFICATE_OF_INCORPORATION` + (`ANNUAL_RETURNS_FILING` or `CERTIFICATE_OF_INCUMBENCY`)    |

- Response: see [Apply response](#apply-response) below.


### Apply for virtual account - Financial declaration

Step 2 of the three-step virtual account application flow: FINANCIAL DECLARATION — source of funds & wealth and tax declarations. It is provided per applicant type:

| Applicant type | Endpoint | Content |
| --- | --- | --- |
| Individual | `POST /api/v1/mm/va/apply/financial/individual` | FINANCIAL DECLARATION (source of funds/wealth, tax declarations) + proof documents |
| Corporate | `POST /api/v1/mm/va/apply/financial/corporate` | FINANCIAL DECLARATION (source of funds/wealth, tax declarations) + proof documents |

- **Step order**: the basic information of the same currency and the same applicant type **must be submitted first**, otherwise the request fails. See [Apply for virtual account - Basic information](#apply-for-virtual-account---basic-information) for the overall flow and re-submission rules.

#### Financial declaration (Individual)

```text
url：/api/v1/mm/va/apply/financial/individual
method：POST
```

|  Parameter  | Type  | Whether Required |                        Description                         |
| :---------: | :---: | :--------------: | :-------------------------------------------------------- |
| currency  |  String  |    Required     | Virtual account currency, e.g. `USD`. Must match the basic information application     |
| source_of_funds  |  Array[String]  |    Required     | Source of funds, multi-select: `CRYPTOCURRENCY_STAKING` / `CRYPTOCURRENCY_MINING` / `EMPLOYMENT_INCOME` / `INHERITANCE` / `INVESTMENTS_OR_TRADING` / `SALE_OF_ASSETS` / `OTHERS`. A document proof (`SOURCE_OF_FUNDS_PROOF`) should be provided for each option declared    |
| source_of_funds_others  |  String  |    Condition when `source_of_funds` contains `OTHERS`     | Source of funds - others description    |
| source_of_wealth  |  Array[String]  |    Required     | Source of wealth, multi-select (same options as `source_of_funds`). A document proof (`SOURCE_OF_WEALTH_PROOF`) should be provided for each option declared    |
| source_of_wealth_others  |  String  |    Condition when `source_of_wealth` contains `OTHERS`     | Source of wealth - others description    |
| tax_declarations  |  Array[Object]  |    Required     | Tax declarations (jurisdictions of tax residence), at least one. Each item: `{"country_of_jurisdiction": "SGP"}` (3-letter country code)    |
| documents  |  Array[Object]  |    Optional     | Supporting proofs: `SOURCE_OF_FUNDS_PROOF` / `SOURCE_OF_WEALTH_PROOF` / `OTHER`, see [documents item](#documents-item)    |

- Request example (individual):

```json
{
    "currency": "USD",
    "source_of_funds": ["EMPLOYMENT_INCOME", "INVESTMENTS_OR_TRADING"],
    "source_of_wealth": ["EMPLOYMENT_INCOME", "INVESTMENTS_OR_TRADING"],
    "tax_declarations": [
        {"country_of_jurisdiction": "SGP"}
    ],
    "documents": [
        {
            "doc_type": "SOURCE_OF_FUNDS_PROOF",
            "file_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
        }
    ]
}
```

#### Financial declaration (Corporate)

```text
url：/api/v1/mm/va/apply/financial/corporate
method：POST
```

|  Parameter  | Type  | Whether Required |                        Description                         |
| :---------: | :---: | :--------------: | :-------------------------------------------------------- |
| currency  |  String  |    Required     | Virtual account currency, e.g. `USD`. Must match the basic information application     |
| source_of_funds  |  Array[String]  |    Required     | Source of funds, multi-select: `BUSINESS_ACTIVITY` / `BUSINESS_LOAN` / `CRYPTOCURRENCY_MINING` / `CRYPTOCURRENCY_STAKING` / `INVESTMENTS_OR_TRADING` / `SALE_OF_ASSETS` / `SHAREHOLDER_OR_INVESTOR_FUNDS` / `OTHERS`. A document proof (`SOURCE_OF_FUNDS_PROOF`) should be provided for each option declared    |
| source_of_funds_others  |  String  |    Condition when `source_of_funds` contains `OTHERS`     | Source of funds - others description    |
| source_of_wealth  |  Array[String]  |    Required     | Source of wealth, multi-select: `BUSINESS_ACTIVITY` / `BUSINESS_LOAN` / `CRYPTOCURRENCY_MINING` / `CRYPTOCURRENCY_STAKING` / `INVESTMENTS_OR_TRADING` / `SALE_OF_ASSETS` / `SHAREHOLDER_OR_INVESTOR_FUNDS`. A document proof (`SOURCE_OF_WEALTH_PROOF`) should be provided for each option declared    |
| tax_declarations  |  Array[Object]  |    Required     | Tax declarations (jurisdictions of tax residence), at least one. Each item: `{"country_of_jurisdiction": "SGP"}` (3-letter country code)    |
| documents  |  Array[Object]  |    Optional     | Supporting proofs: `SOURCE_OF_FUNDS_PROOF` / `SOURCE_OF_WEALTH_PROOF` / `OTHER`, see [documents item](#documents-item)    |

- Request example (corporate):

```json
{
    "currency": "USD",
    "source_of_funds": ["BUSINESS_ACTIVITY"],
    "source_of_wealth": ["BUSINESS_ACTIVITY"],
    "tax_declarations": [
        {"country_of_jurisdiction": "SGP"}
    ],
    "documents": [
        {
            "doc_type": "SOURCE_OF_FUNDS_PROOF",
            "file_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
        }
    ]
}
```

- Response: see [Apply response](#apply-response) below.


### Apply for virtual account - Virtual Asset Client Questionnaire

Step 3 of the three-step virtual account application flow. The same questionnaire is required for both individual and corporate applicants; corporate applicants answer for the entity and its investment decision-makers.

- **Step order**: basic information and financial declaration of the same currency and applicant type must be submitted first. The questionnaire is the final application step.
- **update**: re-calling the endpoint replaces the complete questionnaire answer set. Submit the full `questionnaire` object, not only changed fields. The application editing rules are the same as for the previous steps.
- Answers are stored locally in `kyc_questionnaire` and returned by the apply and list endpoints. They are not sent to the upstream bank.
- All request and response field names use `snake_case`.

| Applicant type | Endpoint |
| --- | --- |
| Individual | `POST /api/v1/mm/va/apply/questionnaire/individual` |
| Corporate | `POST /api/v1/mm/va/apply/questionnaire/corporate` |

#### Virtual Asset Client Questionnaire content

For clients applying to trade virtual assets (VAs) with Native.

For each choice question, enter one letter unless the question says otherwise. Enter monetary figures in HKD or state the currency. If completing the form for an entity, answer for the entity and its investment decision-makers.

**Client details**

- Full legal name.
- Client or application reference (if known).

**Investment objectives questionnaire**

1. Why do you want to trade VAs? Select all that apply.
   - `A`. Long-term investment
   - `B`. Short-term trading
   - `C`. Diversification
   - `D`. Stablecoin payments or settlement
   - `E`. Other (describe in `investment_objectives_other`)
   - Also describe the intended use and approximate planned investment in `intended_use_and_planned_investment`.
2. How long do you expect to hold most of these investments?
   - `A`. Under 1 year
   - `B`. 1 to under 3 years
   - `C`. 3 years or more
   - `D`. Unsure or depends on use
   - State whether the funds could be needed within 12 months (`YES` / `NO` / `UNSURE`). If `YES` or `UNSURE`, explain in `funds_needed_explanation`.
   - Provide approximate amounts or ranges for annual income or cash inflow, net worth and liquid assets.
   - Provide major debts or upcoming commitments (amount and timing), or `None`.
   - Provide current VA holdings with Native and elsewhere, or `None`; include stablecoin names and approximate values if known.
   - Describe investment experience (products traded, years and frequency), or `None`.
3. If a HK$100,000 VA investment fell to HK$60,000 in one month, what would you most likely do?
   - `A`. Sell all
   - `B`. Sell some
   - `C`. Hold
   - `D`. Buy more
   - `E`. Unsure
4. How much of your planned VA investment could you lose while still meeting essential expenses and financial commitments?
   - `A`. None
   - `B`. Some, up to 25%
   - `C`. More than 25% but less than all
   - `D`. All
   - `E`. Unsure
   - Optionally provide additional details about ability to bear losses.

**VA Knowledge Test**

Enter one answer (`A` / `B` / `C` / `D`) per question. `D` means `Unsure` in every question.

1. What can happen to the price of a VA in a short period?
   - `A`. It can fall sharply, including to zero.
   - `B`. It cannot fall below my purchase price.
   - `C`. It changes only when I sell.
   - `D`. Unsure.
2. What could happen if you send a VA to the wrong wallet address?
   - `A`. My bank automatically reverses the transfer.
   - `B`. The trading platform always reimburses me.
   - `C`. I may be unable to recover it.
   - `D`. Unsure.
3. If there are few buyers when you want to sell a VA, what could happen?
   - `A`. I can always sell at the last quoted price.
   - `B`. I may have to wait or accept a lower price.
   - `C`. The issuer must buy it back.
   - `D`. Unsure.
4. Does Hong Kong's Investor Compensation Fund cover losses from VA transactions?
   - `A`. Yes, for all VA transactions.
   - `B`. Yes, whenever I use a licensed VA trading platform.
   - `C`. No.
   - `D`. Unsure.
5. What could happen if a VA trading platform experiences a technical outage?
   - `A`. I may be temporarily unable to trade.
   - `B`. My orders are always guaranteed to execute.
   - `C`. My holdings automatically move to another platform.
   - `D`. Unsure.

**VA Evidence**

Describe VA trading, training and work experience. Enter `None` in a required text field when there is no relevant experience.

- VA trading experience: assets traded, platform or broker, date range and frequency, or `None`.
- VA courses or training: course title, provider and completion date, or `None`.
- VA-related work: employer, role, dates and relevant duties, or `None`.
- Supporting documents: examples include a trading statement or history showing the client's name and trading dates, a course completion certificate, or a letter confirming VA-related duties. Upload one file in each of `supporting_document1` and `supporting_document2` using the [documents item](#documents-item) structure with `doc_type` set to `OTHER`. Do not include passwords, private keys or wallet recovery phrases.
- Document 1: one supporting file.
- Document 2: a second supporting file, if applicable.
- Additional documents or explanation: list other evidence or explain if records are unavailable.

**Client declaration**

By setting `declaration_confirmed` to `true`, the client confirms:

> I confirm that my answers and any supporting documents are accurate to the best of my knowledge. I will tell Native if my circumstances change materially. If signing for an entity, I confirm that I am authorised to do so.

Provide `signature`, `declaration_date` (`DD/MM/YYYY`) and `printed_name_and_role` (name / self or authorised signatory).

#### Client questionnaire (Individual)

```text
url：/api/v1/mm/va/apply/questionnaire/individual
method：POST
```

#### Client questionnaire (Corporate)

```text
url：/api/v1/mm/va/apply/questionnaire/corporate
method：POST
```

Both endpoints use the same request structure:

| Parameter | Type | Whether Required | Description |
| --- | --- | --- | --- |
| currency | String | Required | Virtual account currency; must match the previous two steps |
| questionnaire | Object | Required | Complete questionnaire answers |
| questionnaire.full_legal_name | String | Required | Full legal name of the individual or entity |
| questionnaire.client_application_reference | String | Optional | Client or application reference |
| questionnaire.investment_objectives | Array[String] | Required | Multi-select: `A` / `B` / `C` / `D` / `E` |
| questionnaire.investment_objectives_other | String | Condition when objectives contain `E` | Other investment objective |
| questionnaire.intended_use_and_planned_investment | String | Required | Intended use and approximate amount |
| questionnaire.expected_holding_period | Array[String] | Required | Multi-select: `A` / `B` / `C` / `D` |
| questionnaire.funds_needed_within_dec_months | String | Required | `YES` / `NO` / `UNSURE` |
| questionnaire.funds_needed_explanation | String | Condition when `YES` or `UNSURE` | Explanation of near-term funding need |
| questionnaire.annual_income_or_cash_inflow | String | Required | Approximate amount or range, with currency |
| questionnaire.net_worth | String | Required | Approximate amount or range, with currency |
| questionnaire.liquid_assets | String | Required | Approximate amount or range, with currency |
| questionnaire.major_debts_or_upcoming_commitments | String | Required | Amount and timing, or `None` |
| questionnaire.current_va_holdings | String | Required | Holdings with Native and elsewhere, or `None` |
| questionnaire.stablecoins_included | String | Optional | Stablecoin names and approximate values |
| questionnaire.investment_experience | String | Required | Products, years and frequency, or `None` |
| questionnaire.market_drop_response | Array[String] | Required | Multi-select: `A` / `B` / `C` / `D` / `E` |
| questionnaire.loss_capacity | Array[String] | Required | Multi-select: `A` / `B` / `C` / `D` / `E` |
| questionnaire.loss_capacity_details | String | Optional | Additional ability-to-bear-losses details |
| questionnaire.knowledge_price_risk | String | Required | Knowledge test 1: `A` / `B` / `C` / `D` |
| questionnaire.knowledge_wrong_address | String | Required | Knowledge test 2: `A` / `B` / `C` / `D` |
| questionnaire.knowledge_liquidity_risk | String | Required | Knowledge test 3: `A` / `B` / `C` / `D` |
| questionnaire.knowledge_investor_compensation | String | Required | Knowledge test 4: `A` / `B` / `C` / `D` |
| questionnaire.knowledge_platform_outage | String | Required | Knowledge test 5: `A` / `B` / `C` / `D` |
| questionnaire.va_trading_experience | String | Required | Trading evidence details, or `None` |
| questionnaire.va_courses_or_training | String | Required | Training details, or `None` |
| questionnaire.va_related_work | String | Required | Work experience details, or `None` |
| questionnaire.supporting_document1 | Object | Required | First supporting file, see [documents item](#documents-item); set `doc_type` to `OTHER` |
| questionnaire.supporting_document2 | Object | Optional | Second supporting file, using the same documents item structure |
| questionnaire.additional_documents_or_explanation | String | Optional | Other evidence or explanation |
| questionnaire.declaration_confirmed | Boolean | Required | Must be `true` |
| questionnaire.signature | String | Required | Signature or typed signature |
| questionnaire.declaration_date | String | Required | Format `DD/MM/YYYY` |
| questionnaire.printed_name_and_role | String | Required | Name and `self` or authorised-signatory role |

- Request example (individual; use the corporate endpoint and the entity's details for a corporate application):

```json
{
    "currency": "USD",
    "questionnaire": {
        "full_legal_name": "John Doe",
        "client_application_reference": "APP-2026-001",
        "investment_objectives": ["A", "C"],
        "intended_use_and_planned_investment": "Long-term diversified investment, approximately HKD 100,000",
        "expected_holding_period": ["C"],
        "funds_needed_within_dec_months": "NO",
        "annual_income_or_cash_inflow": "HKD 500,000",
        "net_worth": "HKD 2,000,000",
        "liquid_assets": "HKD 800,000",
        "major_debts_or_upcoming_commitments": "None",
        "current_va_holdings": "None",
        "stablecoins_included": "None",
        "investment_experience": "Stocks, 5 years, monthly",
        "market_drop_response": ["C"],
        "loss_capacity": ["B"],
        "loss_capacity_details": "Essential expenses are covered separately",
        "knowledge_price_risk": "A",
        "knowledge_wrong_address": "C",
        "knowledge_liquidity_risk": "B",
        "knowledge_investor_compensation": "C",
        "knowledge_platform_outage": "A",
        "va_trading_experience": "None",
        "va_courses_or_training": "None",
        "va_related_work": "None",
        "supporting_document1": {
            "doc_type": "OTHER",
            "file_base64": "data:image/jpeg;base64,/9j/4AAQSkZJRg..."
        },
        "supporting_document2": null,
        "additional_documents_or_explanation": null,
        "declaration_confirmed": true,
        "signature": "John Doe",
        "declaration_date": "10/12/2026",
        "printed_name_and_role": "John Doe / self"
    }
}
```

- Response: see [Apply response](#apply-response) below.


#### Apply response

All six apply endpoints (basic, financial and questionnaire for individual/corporate) return the full application record after the upsert:

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": {
        "id": 12,
        "currency": "USD",
        "client_type": "retail",
        "mail": "customer@example.com",
        "virtual_acct_no": null,
        "virtual_iban": null,
        "virtual_acct_status": null,
        "created_and_assigned": 0,
        "reason": null,
        "kyc_basic": {
            "first_name": "John",
            "middle_name": "Michael",
            "last_name": "Doe",
            "contact_number": "+6591234567",
            "occupation": "Software Engineer",
            "address_line1": "1 Raffles Place",
            "address_line2": "#20-61",
            "state_province": "Central Region",
            "postal_code": "048616",
            "business_nature": null,
            "principal_address_line1": null,
            "principal_address_line2": null,
            "principal_city": null,
            "principal_country": null,
            "principal_state_province": null,
            "principal_postal_code": null,
            "documents": [
                {
                    "doc_type": "PROOF_OF_IDENTITY",
                    "file_name": "payone_sgbva_123_proof_of_identity_a1b2c3d4e5f6.jpeg",
                    "file_base64": null,
                    "file_url": "https://xxx.s3.xxx.amazonaws.com/payone_sgbva_123_proof_of_identity_a1b2c3d4e5f6.jpeg"
                }
            ]
        },
        "kyc_financial": {
            "source_of_funds": ["EMPLOYMENT_INCOME", "INVESTMENTS_OR_TRADING"],
            "source_of_funds_others": null,
            "source_of_wealth": ["EMPLOYMENT_INCOME", "INVESTMENTS_OR_TRADING"],
            "source_of_wealth_others": null,
            "tax_declarations": [
                {"country_of_jurisdiction": "SGP"}
            ],
            "documents": [
                {
                    "doc_type": "SOURCE_OF_FUNDS_PROOF",
                    "file_name": "payone_sgbva_123_source_of_funds_proof_b2c3d4e5f6a1.jpeg",
                    "file_base64": null,
                    "file_url": "https://xxx.s3.xxx.amazonaws.com/payone_sgbva_123_source_of_funds_proof_b2c3d4e5f6a1.jpeg"
                }
            ]
        },
        "kyc_questionnaire": {
            "full_legal_name": "John Doe",
            "client_application_reference": "APP-2026-001",
            "investment_objectives": ["A", "C"],
            "intended_use_and_planned_investment": "Long-term diversified investment, approximately HKD 100,000",
            "expected_holding_period": ["C"],
            "funds_needed_within_dec_months": "NO",
            "annual_income_or_cash_inflow": "HKD 500,000",
            "net_worth": "HKD 2,000,000",
            "liquid_assets": "HKD 800,000",
            "major_debts_or_upcoming_commitments": "None",
            "current_va_holdings": "None",
            "stablecoins_included": "None",
            "investment_experience": "Stocks, 5 years, monthly",
            "market_drop_response": ["C"],
            "loss_capacity": ["B"],
            "knowledge_price_risk": "A",
            "knowledge_wrong_address": "C",
            "knowledge_liquidity_risk": "B",
            "knowledge_investor_compensation": "C",
            "knowledge_platform_outage": "A",
            "va_trading_experience": "None",
            "va_courses_or_training": "None",
            "va_related_work": "None",
            "supporting_document1": {
                "doc_type": "OTHER",
                "file_name": "va_123_other_c3d4e5f6a1b2.jpeg",
                "file_base64": null,
                "file_url": "https://xxx.s3.xxx.amazonaws.com/va_123_other_c3d4e5f6a1b2.jpeg"
            },
            "supporting_document2": null,
            "declaration_confirmed": true,
            "signature": "John Doe",
            "declaration_date": "10/12/2026",
            "printed_name_and_role": "John Doe / self"
        },
        "create_time": 1768464200000,
        "update_time": 1768464200000
    }
}
```

| Parameter |  Type  |          Description          |
| :--------: | :----: | :------------------------------ |
|   id   | long |        Local application record id              |
|   currency   | String |        Virtual account currency              |
|   client_type   | String |        Applicant type: `retail` (individual) / `corporate` (enterprise)              |
|   mail   | String |        Contact email used for the application              |
|   virtual_acct_no   | String |        Virtual account number, assigned after approval (`null` before that)              |
|   virtual_iban   | String |        Virtual IBAN, assigned after approval (`null` before that)              |
|   virtual_acct_status   | String |        Virtual account status: `A`: success; `F`: failed; `null` when no account status is available              |
|   created_and_assigned   | int |        Review status: `0`-PENDING_REVIEW, `1`-APPROVED (account created), `2`-REJECTED, `3`-CREATE_FAILED (can be reviewed again)              |
|   reason   | String |        Reject / failure reason              |
|   kyc_basic   | Object |        KYC info of the basic information step (stored locally, not sent to the bank). `documents[].file_url` is the uploaded S3 file URL and `documents[].file_name` is the server-generated file name; `file_base64` is always `null` here              |
|   kyc_financial   | Object |        KYC info of the financial declaration step (stored locally, not sent to the bank); document fields follow the same rules as `kyc_basic`. `null` when the financial declaration step has not been submitted yet              |
|   kyc_questionnaire   | Object |        Virtual asset client questionnaire answers, using the same structure as the questionnaire request. Each supporting document contains the server-generated `file_name` and S3 `file_url`; `file_base64` is always `null`. `null` before submission              |
|   create_time   | long |        Creation time, `UNIX` timestamp in milliseconds              |
|   update_time   | long |        Last update time, `UNIX` timestamp in milliseconds              |

Note: only one application is kept per customer per currency. The three steps must be submitted in order: basic information, financial declaration, then questionnaire. Re-submitting any step while the application is `0`-PENDING_REVIEW, `2`-REJECTED or `3`-CREATE_FAILED updates that step's data and returns the status to `0`-PENDING_REVIEW; once the application is `1`-APPROVED it is locked and any re-submission returns an error.

- Webhook: all six apply endpoints use the [Virtual account status event](#virtual-account-status-event) (`virtual-account-status`). Match the event by application `id` and `currency`; it reports `APPROVED`, `REJECTED` or `CREATE_FAILED`, together with the assigned account details when approved. The initial submission response is not a review result.


### Query virtual account list

Query all virtual account applications/accounts of the authenticated customer, including the review status, all three steps (`kyc_basic` / `kyc_financial` / `kyc_questionnaire`) and the assigned virtual account number after approval. Typically used to poll the review result and retrieve saved answers for editing.

```text
url：/api/v1/mm/va/list
method：GET
```

- Request (query parameters, all optional):

|  Parameter  | Type  | Whether Required |                        Description                         |
| :---------: | :---: | :--------------: | :-------------------------------------------------------- |
| mail  |  String  |    Optional     | Filter by the contact email used for the application (exact match)    |
| currency  |  String  |    Optional     | Filter by virtual account currency, e.g. `USD` (case-insensitive)    |
| client_type  |  String  |    Optional     | Filter by applicant type: `retail` (individual) / `corporate` (enterprise)    |

- Response:

```json
{
    "code": 0,
    "msg": "SUCCESS",
    "result": [
        {
            "id": 12,
            "currency": "USD",
            "client_type": "retail",
            "mail": "customer@example.com",
            "virtual_acct_no": "847201935762",
            "virtual_iban": "SG83BANK0000847201935762",
            "virtual_acct_status": "A",
            "created_and_assigned": 1,
            "reason": null,
            "kyc_basic": {
                "first_name": "John",
                "middle_name": "Michael",
                "last_name": "Doe",
                "full_name": null,
                "date": "01011990",
                "nationality": "SGP",
                "id_type": "P",
                "id_number": "E1234567A",
                "contact_number": "+6591234567",
                "occupation": "Software Engineer",
                "address_line1": "1 Raffles Place",
                "address_line2": "#20-61",
                "city": "Singapore",
                "country": "SGP",
                "state_province": "Central Region",
                "postal_code": "048616",
                "business_nature": null,
                "principal_address_line1": null,
                "principal_address_line2": null,
                "principal_city": null,
                "principal_country": null,
                "principal_state_province": null,
                "principal_postal_code": null,
                "documents": [
                    {
                        "doc_type": "PROOF_OF_IDENTITY",
                        "file_name": "payone_sgbva_123_proof_of_identity_a1b2c3d4e5f6.jpeg",
                        "file_base64": null,
                        "file_url": "https://xxx.s3.xxx.amazonaws.com/payone_sgbva_123_proof_of_identity_a1b2c3d4e5f6.jpeg"
                    }
                ]
            },
            "kyc_financial": {
                "source_of_funds": ["EMPLOYMENT_INCOME", "INVESTMENTS_OR_TRADING"],
                "source_of_funds_others": null,
                "source_of_wealth": ["EMPLOYMENT_INCOME", "INVESTMENTS_OR_TRADING"],
                "source_of_wealth_others": null,
                "tax_declarations": [
                    {"country_of_jurisdiction": "SGP"}
                ],
                "documents": [
                    {
                        "doc_type": "SOURCE_OF_FUNDS_PROOF",
                        "file_name": "payone_sgbva_123_source_of_funds_proof_b2c3d4e5f6a1.jpeg",
                        "file_base64": null,
                        "file_url": "https://xxx.s3.xxx.amazonaws.com/payone_sgbva_123_source_of_funds_proof_b2c3d4e5f6a1.jpeg"
                    }
                ]
            },
            "kyc_questionnaire": {
                "full_legal_name": "John Doe",
                "client_application_reference": "APP-2026-001",
                "investment_objectives": ["A", "C"],
                "intended_use_and_planned_investment": "Long-term diversified investment, approximately HKD 100,000",
                "expected_holding_period": ["C"],
                "funds_needed_within_dec_months": "NO",
                "annual_income_or_cash_inflow": "HKD 500,000",
                "net_worth": "HKD 2,000,000",
                "liquid_assets": "HKD 800,000",
                "major_debts_or_upcoming_commitments": "None",
                "current_va_holdings": "None",
                "stablecoins_included": "None",
                "investment_experience": "Stocks, 5 years, monthly",
                "market_drop_response": ["C"],
                "loss_capacity": ["B"],
                "knowledge_price_risk": "A",
                "knowledge_wrong_address": "C",
                "knowledge_liquidity_risk": "B",
                "knowledge_investor_compensation": "C",
                "knowledge_platform_outage": "A",
                "va_trading_experience": "None",
                "va_courses_or_training": "None",
                "va_related_work": "None",
                "supporting_document1": {
                "doc_type": "OTHER",
                "file_name": "va_123_other_c3d4e5f6a1b2.jpeg",
                "file_base64": null,
                "file_url": "https://xxx.s3.xxx.amazonaws.com/va_123_other_c3d4e5f6a1b2.jpeg"
            },
            "supporting_document2": null,
                "declaration_confirmed": true,
                "signature": "John Doe",
                "declaration_date": "10/12/2026",
                "printed_name_and_role": "John Doe / self"
            },
            "create_time": 1768464200000,
            "update_time": 1768550600000
        },
        {
            "id": 10,
            "currency": "EUR",
            "client_type": "corporate",
            "mail": "ops@example.com",
            "virtual_acct_no": null,
            "virtual_iban": null,
            "virtual_acct_status": null,
            "created_and_assigned": 2,
            "reason": "KYC address incomplete",
            "kyc_basic": null,
            "kyc_financial": null,
            "kyc_questionnaire": null,
            "create_time": 1768377800000,
            "update_time": 1768464200000
        }
    ]
}
```


| Parameter |  Type  |          Description          |
| :--------: | :----: | :------------------------------ |
|   id   | long |        Local application record id              |
|   currency   | String |        Virtual account currency              |
|   client_type   | String |        Applicant type: `retail` (individual) / `corporate` (enterprise)              |
|   mail   | String |        Contact email used for the application              |
|   virtual_acct_no   | String |        Virtual account number, assigned after approval (`null` before that)              |
|   virtual_iban   | String |        Virtual IBAN, assigned after approval (`null` before that)              |
|   virtual_acct_status   | String |        Virtual account status: `A`: success; `F`: failed; `null` when no account status is available              |
|   created_and_assigned   | int |        Review status: `0`-PENDING_REVIEW, `1`-APPROVED (account created), `2`-REJECTED, `3`-CREATE_FAILED (can be reviewed again)              |
|   reason   | String |        Reject / failure reason              |
|   kyc_basic   | Object |        KYC info of the basic information step (same structure as the apply response); `null` when this step has not been submitted yet              |
|   kyc_financial   | Object |        KYC info of the financial declaration step (same structure as the apply response); `null` when this step has not been submitted yet              |
|   kyc_questionnaire   | Object |        Questionnaire answers (same structure as the questionnaire request); `null` when this step has not been submitted yet              |
|   create_time   | long |        Creation time, `UNIX` timestamp in milliseconds              |
|   update_time   | long |        Last update time, `UNIX` timestamp in milliseconds              |




## Webhook


After configuring the Webhook URL in the Dashboard, your endpoint receives an HTTP `POST` request with a JSON body. Verify the `Signature` header before processing or acknowledging any event.

All non-query MM operations covered by this document have a corresponding status event. Query/list/rate/history endpoints do not generate Webhook events.

| action | Related API operation | When the event is sent |
| --- | --- | --- |
| `deposit-status` | [Deposit asset](#deposit-asset) | On-chain verification finishes and the deposit is credited or fails |
| `exchange-status` | [Sell crypto](#sell-crypto), [Buy crypto](#buy-crypto), [Exchange order (Deprecated)](#exchange-order-deprecated) | Platform review completes and the order becomes `SUCCESS` or `FAILED` |
| `virtual-account-status` | All six [virtual account application](#apply-for-virtual-account---basic-information) endpoints | Application review finishes with `APPROVED`, `REJECTED` or `CREATE_FAILED` |

A successful synchronous API response only means that the request was accepted. Use the corresponding Webhook for the asynchronous result. If the API request itself returns a non-zero `code`, the operation was not accepted and no subsequent status event should be expected for that request.

### Event delivery and acknowledgement

The outer event envelope has the following structure:

| Parameter | Type | Description |
| --- | --- | --- |
| action | String | Event type; see the event sections below |
| events | String[] | One or more events. **Each array element is a JSON-encoded string, not a JSON object**; parse each element before reading its fields |
| events[n].id | String | Unique event ID. Use it for idempotent processing and deduplication |
| events[n].create_time | long | Event creation time, `UNIX` timestamp in milliseconds |
| events[n].params | Object | Event-specific content, documented below |

Example outer envelope (the escaped quotes are required because the event is a string):

```json
{
    "action": "exchange-status",
    "events": [
        "{\"id\":\"evt_01JEXAMPLE0001\",\"create_time\":1768550600000,\"params\":{\"tx_id\":\"2011710781042962432\",\"transaction_type\":\"sell\",\"status\":\"SUCCESS\"}}"
    ]
}
```

The request headers are:

| Parameter | Type | Description |
| --- | --- | --- |
| Signature | String | Webhook request signature |
| Timestamp | String | Signature timestamp, `UNIX` timestamp in milliseconds |

```text
Timestamp: 1585310160226
Signature: UqAwtsx9HF3s5yJh/c8luvUITZNXE/f3aujwndnXLBU=
```

How to verify the signature: [Example](https://github.com/paycrypto-com/paycrypto-sdk-java/blob/master/src/test/java/com/railone/open/api/test/NotificationTest.java).

After successfully verifying and accepting the event, return the following JSON response. **Returning `code: 0` acknowledges the event and prevents further retries.**

| Parameter | Type | Description |
| --- | --- | --- |
| code | int | `0`: successful; any other value: failure |
| msg | String | Response message |

```json
{
    "code": 0,
    "msg": "SUCCESS"
}
```

Delivery and processing requirements:

- Return `code: 0` only after signature verification succeeds and the event can be processed safely. An invalid signature, non-zero `code`, invalid response body, connection failure or timeout is treated as a failed delivery and may be retried.
- Retries can deliver the same event more than once. Deduplicate by `events[n].id`; do not create a second deposit, exchange or virtual account operation when handling a duplicate.
- A request may contain multiple events. Parse and process every element of `events`, not only the first one.
- Do not rely on delivery order. Use the business ID and status-change time in `params`, and use the relevant query endpoint to reconcile the latest state when necessary.
- Webhook delivery is asynchronous and is not a replacement for reconciliation. You can still poll [Exchange history](#exchange-history) or [Query virtual account list](#query-virtual-account-list) as a fallback.


### Deposit status event

Sent after a deposit submitted through `POST /api/v1/mm/customer/asset/deposit` completes on-chain verification. A successful API response to `/deposit` does **not** mean that the balance has already been credited; wait for this event or poll [Exchange history](#exchange-history) with `type=deposit`.

```text
action: deposit-status
```

`events[n].params`:

| Parameter | Type | Description |
| --- | --- | --- |
| order_no | String | Deposit reference; matches `order_no` in [Exchange history](#exchange-history) |
| tx_hash | String | On-chain transaction hash declared in the deposit request |
| uni_asset_code | String | Credited asset, e.g. `USDT_TRC20`, `USDT_ERC20`, `USDC_ERC20` |
| amount | String | Actual on-chain deposit amount |
| status | String | `SUCCESS`: credited to the customer balance; `FAILED`: verification or crediting failed |
| reason | String | Failure reason; `null` when not applicable |
| tx_time | long | Last status-change time, `UNIX` timestamp in milliseconds |

Example:

```json
{
    "action": "deposit-status",
    "events": [
        "{\"id\":\"evt_deposit_0001\",\"create_time\":1768550600000,\"params\":{\"order_no\":\"2011710781042962400\",\"tx_hash\":\"0x8f2f...a91c\",\"uni_asset_code\":\"USDT_ERC20\",\"amount\":\"1000\",\"status\":\"SUCCESS\",\"reason\":null,\"tx_time\":1768550590000}}"
    ]
}
```

The parsed `events[0]` object is:

```json
{
    "id": "evt_deposit_0001",
    "create_time": 1768550600000,
    "params": {
        "order_no": "2011710781042962400",
        "tx_hash": "0x8f2f...a91c",
        "uni_asset_code": "USDT_ERC20",
        "amount": "1000",
        "status": "SUCCESS",
        "reason": null,
        "tx_time": 1768550590000
    }
}
```

For a failed deposit, `status` is `FAILED` and `reason` contains the available failure details. Do not credit the customer balance based solely on a successful `/deposit` API response.


### Exchange status event

Sent when an order created by any of the following endpoints finishes platform review:

- `POST /api/v1/mm/customer/asset/exchange/sell`
- `POST /api/v1/mm/customer/asset/exchange/buy`
- `POST /api/v1/mm/customer/asset/exchange/order` (deprecated)

All three operations use the same event structure. `transaction_type` identifies a sell or buy order.

```text
action: exchange-status
```

`events[n].params`:

| Parameter | Type | Description |
| --- | --- | --- |
| tx_id | String | Exchange order ID returned by the sell/buy API; matches `order_no` in [Exchange history](#exchange-history) |
| transaction_type | String | `sell` or `buy` |
| from_uni_asset_code | String | Asset paid by the customer |
| from_amount | String | Amount paid by the customer |
| to_uni_asset_code | String | Asset received by the customer or payee |
| to_amount | String | Final amount after fee and exchange-rate conversion |
| fee | String | Executed fee, denominated in `from_uni_asset_code` |
| status | String | `SUCCESS`: completed; `FAILED`: failed |
| reason | String | Failure reason; `null` when not applicable |
| created_at | String | Order creation time, ISO-8601 UTC |
| updated_at | String | Last status-change time, ISO-8601 UTC |

Sell order example:

```json
{
    "action": "exchange-status",
    "events": [
        "{\"id\":\"evt_exchange_0001\",\"create_time\":1768550600000,\"params\":{\"tx_id\":\"2011710781042962432\",\"transaction_type\":\"sell\",\"from_uni_asset_code\":\"USDT_TRC20\",\"from_amount\":\"1000\",\"to_uni_asset_code\":\"USD\",\"to_amount\":\"997\",\"fee\":\"3\",\"status\":\"SUCCESS\",\"reason\":null,\"created_at\":\"2026-01-15T08:03:20.000+00:00\",\"updated_at\":\"2026-01-16T08:03:20.000+00:00\"}}"
    ]
}
```

Buy orders use the same fields, with `transaction_type: "buy"`, a fiat `from_uni_asset_code` and a crypto `to_uni_asset_code`. Orders created through the deprecated `/exchange/order` endpoint are identified in the same way according to their actual direction.

The initial API response may contain `status: "INIT"`; this is not the final result. The Webhook reports the terminal `SUCCESS` or `FAILED` status. If a notification is delayed, query [Exchange history](#exchange-history) and reconcile by `tx_id` / `order_no` (`tx_status: 1` = success, `tx_status: 4` = failed).


### Virtual account status event

Sent when review finishes for an application created or updated through any of these endpoints:

- `POST /api/v1/mm/va/apply/basic/individual`
- `POST /api/v1/mm/va/apply/basic/corporate`
- `POST /api/v1/mm/va/apply/financial/individual`
- `POST /api/v1/mm/va/apply/financial/corporate`
- `POST /api/v1/mm/va/apply/questionnaire/individual`
- `POST /api/v1/mm/va/apply/questionnaire/corporate`

The basic-information, financial-declaration and questionnaire calls update the same application for a customer and currency. They therefore share one `virtual-account-status` event rather than producing separate event types. Re-submitting a step updates the application; the next event is sent when the new review reaches a terminal result.

```text
action: virtual-account-status
```

`events[n].params`:

| Parameter | Type | Description |
| --- | --- | --- |
| id | long | Local application record ID returned by the apply API |
| currency | String | Virtual account currency, e.g. `USD` |
| client_type | String | `retail` (individual) or `corporate` (enterprise) |
| created_and_assigned | int | `1`: `APPROVED` and account created; `2`: `REJECTED`; `3`: `CREATE_FAILED` |
| virtual_acct_no | String | Assigned virtual account number after approval; `null` otherwise |
| virtual_iban | String | Assigned virtual IBAN after approval; `null` otherwise |
| virtual_acct_status | String | Virtual account status: `A`: success; `F`: failed; `null` when no account status is available |
| reason | String | Rejection or account-creation failure reason; `null` when not applicable |
| update_time | long | Last application update time, `UNIX` timestamp in milliseconds |

Approved application example:

```json
{
    "action": "virtual-account-status",
    "events": [
        "{\"id\":\"evt_va_0001\",\"create_time\":1768550600000,\"params\":{\"id\":12,\"currency\":\"USD\",\"client_type\":\"retail\",\"created_and_assigned\":1,\"virtual_acct_no\":\"847201935762\",\"virtual_iban\":\"SG83BANK0000847201935762\",\"virtual_acct_status\":\"A\",\"reason\":null,\"update_time\":1768550600000}}"
    ]
}
```

For `created_and_assigned: 2` (`REJECTED`) or `3` (`CREATE_FAILED`), inspect `reason`; account fields can be `null`. The event intentionally contains only application identifiers, account assignment and review status. Call [Query virtual account list](#query-virtual-account-list) when the full KYC application record is required.

`created_and_assigned: 0` (`PENDING_REVIEW`) is an intermediate state and does not represent a completed review. Do not treat submission of either application step as approval.


### Test push events

```text
url：/api/v1/events/test
method：POST
```

- Request:

|  Parameter   |  Type  | Whether Required |        Description        |
| :----------: | :----: | :--------------: | :-----------------------: |

- Response:

| Parameter| Type|Description |
| --- | --- |--- |
| action |String |  `test` |
| events[n].params |Object | event parameters |

Example：
```
{
    "action": "test",
    "events": [
        "{\"id\":\"bc76488ddda4\",\"create_time\":1585293811000,\"params\":{}}"
    ]
}

events element convert string to json:
{
       "id": "bc76488ddda4",
       "create_time": 1585293811000,
       "params":{
       }
}
```


## Error Codes


### Business Logic Error Codes

| Status Code | Description                                                 |
| :---------: | ----------------------------------------------------------- |
|      0      | Succesful                                                   |
|   111001    | Request parameter error                                     |
|   111049    | Coin type not supported                                     |
|   111074    | Amount is not within the advertiser limit                   |
|   111082    | Wallet address error (address not in approved whitelist)    |
|   111093    | Invalid parameters                                          |
|   101040    | Account not found                                           |
|   101051    | The tx_hash already exists (deposit already declared)       |
|   101052    | Insufficient wallet balance                                 |
|   101055    | Address status abnormal (not approved yet)                  |
|   101056    | Multiple approved receivers found, please specify receive_id |
|   101057    | Multiple approved whitelist addresses found, please specify address |
|   112016    | Receiver currency does not match the order currency         |
|   15009     | Transaction hash does not match (wrong `to` address etc.)   |
|   119012    | Rate error                                                  |
|   130002    | Data not found (e.g. receiver / asset not configured)       |
|   130015    | Status abnormal                                             |
|   130018    | Insufficient balance                                        |

### Identity Authentication Error Codes

| Status Code | Description                 |
| :---------: | --------------------------- |
|   112001    | Request timed out           |
|   112002    | Illegal access privileges   |
|   112003    | Invalid IP address          |
|   112004    | Invalid timestamp           |
|   112005    | Verification failure        |
|   112006    | Invalid verification format |
|   112007    | Invalid signature           |
|   112008    | Specified app key not found |
|   112009    | Invalid app key secret      |
|   112010    | Invalid request header      |

### Abnormal Status Error Codes

| Status Code | Description           |
| :---------: | --------------------- |
|   119001    | Service unusable      |
|   119002    | Communication error   |
|   119003    | Data encryption error |
|   119004    | Data decryption error |
|   119005    | Too many API requests |
|   119006    | Unauthorized API      |
|   119007    | Public key format error |
