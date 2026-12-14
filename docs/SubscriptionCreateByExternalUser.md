

# SubscriptionCreateByExternalUser


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**externalUserId** | **String** |  |  |
|**phone** | **String** |  |  [optional] |
|**priceId** | **String** |  |  |
|**trial** | [**SubscriptionCreateTrial**](SubscriptionCreateTrial.md) |  |  [optional] |
|**trialPeriod** | [**TrialPeriodEnum**](#TrialPeriodEnum) |  |  [optional] |
|**trialEnd** | [**GetOutboundPayment200ResponseDataInnerCreatedAt**](GetOutboundPayment200ResponseDataInnerCreatedAt.md) |  |  [optional] |
|**startedAt** | [**GetOutboundPayment200ResponseDataInnerCreatedAt**](GetOutboundPayment200ResponseDataInnerCreatedAt.md) |  |  [optional] |
|**expiresAt** | [**GetOutboundPayment200ResponseDataInnerCreatedAt**](GetOutboundPayment200ResponseDataInnerCreatedAt.md) |  |  [optional] |



## Enum: TrialPeriodEnum

| Name | Value |
|---- | -----|
| _1_WEEK | &quot;1_week&quot; |
| _1_MONTH | &quot;1_month&quot; |
| _1_YEAR | &quot;1_year&quot; |



