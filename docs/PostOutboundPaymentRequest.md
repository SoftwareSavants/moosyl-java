

# PostOutboundPaymentRequest


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**amount** | [**PostOutboundPaymentRequestAmount**](PostOutboundPaymentRequestAmount.md) |  |  |
|**feeMode** | [**FeeModeEnum**](#FeeModeEnum) |  |  [optional] |
|**method** | [**MethodEnum**](#MethodEnum) |  |  |
|**walletProvider** | [**WalletProviderEnum**](#WalletProviderEnum) |  |  [optional] |
|**phoneNumber** | **String** | Required for wallet transfers: the recipient&#39;s 8-digit number. |  [optional] |
|**bankName** | **String** | Required for bank transfers: one of Moosyl&#39;s supported banks. |  [optional] |
|**iban** | **String** | Required for bank transfers: a Mauritanian IBAN (MR…). |  [optional] |
|**recipientName** | **String** | Required for bank transfers: the account holder. |  [optional] |
|**reference** | **String** | Your own reference, e.g. an order or payroll ID. |  [optional] |
|**description** | **String** |  |  [optional] |
|**metadata** | **Object** |  |  [optional] |



## Enum: FeeModeEnum

| Name | Value |
|---- | -----|
| ON_TOP | &quot;on_top&quot; |
| INCLUDED | &quot;included&quot; |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| WALLET | &quot;wallet&quot; |
| BANK_TRANSFER | &quot;bank_transfer&quot; |



## Enum: WalletProviderEnum

| Name | Value |
|---- | -----|
| BANKILY | &quot;bankily&quot; |
| MASRIVI | &quot;masrivi&quot; |
| SEDAD | &quot;sedad&quot; |
| BIM_BANK | &quot;bim_bank&quot; |
| AMANTY | &quot;amanty&quot; |
| BCI_PAY | &quot;bci_pay&quot; |



