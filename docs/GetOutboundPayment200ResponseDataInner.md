

# GetOutboundPayment200ResponseDataInner


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **String** |  |  |
|**environmentId** | **String** |  |  |
|**amount** | **BigDecimal** | What the recipient receives, in MRU. |  |
|**fee** | **BigDecimal** | The fee, in MRU. amount + fee is what left your balance, whichever feeMode was used. |  |
|**feeRate** | **BigDecimal** |  |  |
|**method** | [**MethodEnum**](#MethodEnum) |  |  |
|**walletProvider** | **String** |  |  |
|**phoneNumber** | **String** |  |  |
|**bankName** | **String** |  |  |
|**iban** | **String** |  |  |
|**recipientName** | **String** |  |  |
|**reference** | **String** |  |  |
|**description** | **String** |  |  |
|**metadata** | **Object** |  |  |
|**idempotencyKey** | **String** |  |  |
|**status** | [**StatusEnum**](#StatusEnum) |  |  |
|**providerReference** | **String** |  |  |
|**failureReason** | **String** |  |  |
|**sentAt** | [**GetOutboundPayment200ResponseDataInnerSentAt**](GetOutboundPayment200ResponseDataInnerSentAt.md) |  |  |
|**failedAt** | [**GetOutboundPayment200ResponseDataInnerSentAt**](GetOutboundPayment200ResponseDataInnerSentAt.md) |  |  |
|**cancelledAt** | [**GetOutboundPayment200ResponseDataInnerSentAt**](GetOutboundPayment200ResponseDataInnerSentAt.md) |  |  |
|**createdAt** | [**GetOutboundPayment200ResponseDataInnerCreatedAt**](GetOutboundPayment200ResponseDataInnerCreatedAt.md) |  |  |
|**updatedAt** | [**GetOutboundPayment200ResponseDataInnerCreatedAt**](GetOutboundPayment200ResponseDataInnerCreatedAt.md) |  |  |



## Enum: MethodEnum

| Name | Value |
|---- | -----|
| WALLET | &quot;wallet&quot; |
| BANK_TRANSFER | &quot;bank_transfer&quot; |



## Enum: StatusEnum

| Name | Value |
|---- | -----|
| PENDING | &quot;pending&quot; |
| PROCESSING | &quot;processing&quot; |
| SENT | &quot;sent&quot; |
| FAILED | &quot;failed&quot; |
| CANCELLED | &quot;cancelled&quot; |



