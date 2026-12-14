# OutboundPaymentApi

All URIs are relative to *http://localhost*

| Method | HTTP request | Description |
|------------- | ------------- | -------------|
| [**getBalance**](OutboundPaymentApi.md#getBalance) | **GET** /balance | Get balance |
| [**getOutboundPayment**](OutboundPaymentApi.md#getOutboundPayment) | **GET** /outbound-payment | List outbound payments |
| [**getOutboundPaymentById**](OutboundPaymentApi.md#getOutboundPaymentById) | **GET** /outbound-payment/{id} | Get outbound payment |
| [**postOutboundPayment**](OutboundPaymentApi.md#postOutboundPayment) | **POST** /outbound-payment | Create outbound payment |
| [**postOutboundPaymentByIdCancel**](OutboundPaymentApi.md#postOutboundPaymentByIdCancel) | **POST** /outbound-payment/{id}/cancel | Cancel outbound payment |


<a id="getBalance"></a>
# **getBalance**
> GetBalance200Response getBalance()

Get balance

Your environment&#39;s balance and what outbound payments can spend. Requires secret API key.

### Example
```java
// Import classes:
import com.moosyl.ApiClient;
import com.moosyl.ApiException;
import com.moosyl.Configuration;
import com.moosyl.auth.*;
import com.moosyl.models.*;
import com.moosyl.api.OutboundPaymentApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure API key authorization: ApiKey
    ApiKeyAuth ApiKey = (ApiKeyAuth) defaultClient.getAuthentication("ApiKey");
    ApiKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKey.setApiKeyPrefix("Token");

    OutboundPaymentApi apiInstance = new OutboundPaymentApi(defaultClient);
    try {
      GetBalance200Response result = apiInstance.getBalance();
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OutboundPaymentApi#getBalance");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters
This endpoint does not need any parameter.

### Return type

[**GetBalance200Response**](GetBalance200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

<a id="getOutboundPayment"></a>
# **getOutboundPayment**
> GetOutboundPayment200Response getOutboundPayment(page, pageSize, status)

List outbound payments

Newest first. Requires secret API key.

### Example
```java
// Import classes:
import com.moosyl.ApiClient;
import com.moosyl.ApiException;
import com.moosyl.Configuration;
import com.moosyl.auth.*;
import com.moosyl.models.*;
import com.moosyl.api.OutboundPaymentApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure API key authorization: ApiKey
    ApiKeyAuth ApiKey = (ApiKeyAuth) defaultClient.getAuthentication("ApiKey");
    ApiKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKey.setApiKeyPrefix("Token");

    OutboundPaymentApi apiInstance = new OutboundPaymentApi(defaultClient);
    GetProductsPageParameter page = new GetProductsPageParameter(); // GetProductsPageParameter | 
    GetProductsPageParameter pageSize = new GetProductsPageParameter(); // GetProductsPageParameter | 
    String status = "pending"; // String | 
    try {
      GetOutboundPayment200Response result = apiInstance.getOutboundPayment(page, pageSize, status);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OutboundPaymentApi#getOutboundPayment");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **page** | [**GetProductsPageParameter**](.md)|  | [optional] |
| **pageSize** | [**GetProductsPageParameter**](.md)|  | [optional] |
| **status** | **String**|  | [optional] [enum: pending, processing, sent, failed, cancelled] |

### Return type

[**GetOutboundPayment200Response**](GetOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

<a id="getOutboundPaymentById"></a>
# **getOutboundPaymentById**
> PostOutboundPayment200Response getOutboundPaymentById(id)

Get outbound payment

Requires secret API key.

### Example
```java
// Import classes:
import com.moosyl.ApiClient;
import com.moosyl.ApiException;
import com.moosyl.Configuration;
import com.moosyl.auth.*;
import com.moosyl.models.*;
import com.moosyl.api.OutboundPaymentApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure API key authorization: ApiKey
    ApiKeyAuth ApiKey = (ApiKeyAuth) defaultClient.getAuthentication("ApiKey");
    ApiKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKey.setApiKeyPrefix("Token");

    OutboundPaymentApi apiInstance = new OutboundPaymentApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      PostOutboundPayment200Response result = apiInstance.getOutboundPaymentById(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OutboundPaymentApi#getOutboundPaymentById");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**|  | |

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

<a id="postOutboundPayment"></a>
# **postOutboundPayment**
> PostOutboundPayment200Response postOutboundPayment(idempotencyKey, postOutboundPaymentRequest)

Create outbound payment

Sends money from your balance to a wallet or a bank account. The amount plus the fee is set aside immediately (deposits first, then collected money); the transfer is then sent by Moosyl. Requires secret API key and an Idempotency-Key header.

### Example
```java
// Import classes:
import com.moosyl.ApiClient;
import com.moosyl.ApiException;
import com.moosyl.Configuration;
import com.moosyl.auth.*;
import com.moosyl.models.*;
import com.moosyl.api.OutboundPaymentApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure API key authorization: ApiKey
    ApiKeyAuth ApiKey = (ApiKeyAuth) defaultClient.getAuthentication("ApiKey");
    ApiKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKey.setApiKeyPrefix("Token");

    OutboundPaymentApi apiInstance = new OutboundPaymentApi(defaultClient);
    String idempotencyKey = "idempotencyKey_example"; // String | 
    PostOutboundPaymentRequest postOutboundPaymentRequest = new PostOutboundPaymentRequest(); // PostOutboundPaymentRequest | 
    try {
      PostOutboundPayment200Response result = apiInstance.postOutboundPayment(idempotencyKey, postOutboundPaymentRequest);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OutboundPaymentApi#postOutboundPayment");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **idempotencyKey** | **String**|  | |
| **postOutboundPaymentRequest** | [**PostOutboundPaymentRequest**](PostOutboundPaymentRequest.md)|  | |

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: application/json, application/x-www-form-urlencoded, multipart/form-data
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |
| **201** | Response for status 201 |  -  |

<a id="postOutboundPaymentByIdCancel"></a>
# **postOutboundPaymentByIdCancel**
> PostOutboundPayment200Response postOutboundPaymentByIdCancel(id)

Cancel outbound payment

Cancels a transfer that&#39;s still pending; its amount and fee go back to your balance. Requires secret API key.

### Example
```java
// Import classes:
import com.moosyl.ApiClient;
import com.moosyl.ApiException;
import com.moosyl.Configuration;
import com.moosyl.auth.*;
import com.moosyl.models.*;
import com.moosyl.api.OutboundPaymentApi;

public class Example {
  public static void main(String[] args) {
    ApiClient defaultClient = Configuration.getDefaultApiClient();
    defaultClient.setBasePath("http://localhost");
    
    // Configure API key authorization: ApiKey
    ApiKeyAuth ApiKey = (ApiKeyAuth) defaultClient.getAuthentication("ApiKey");
    ApiKey.setApiKey("YOUR API KEY");
    // Uncomment the following line to set a prefix for the API key, e.g. "Token" (defaults to null)
    //ApiKey.setApiKeyPrefix("Token");

    OutboundPaymentApi apiInstance = new OutboundPaymentApi(defaultClient);
    UUID id = UUID.randomUUID(); // UUID | 
    try {
      PostOutboundPayment200Response result = apiInstance.postOutboundPaymentByIdCancel(id);
      System.out.println(result);
    } catch (ApiException e) {
      System.err.println("Exception when calling OutboundPaymentApi#postOutboundPaymentByIdCancel");
      System.err.println("Status code: " + e.getCode());
      System.err.println("Reason: " + e.getResponseBody());
      System.err.println("Response headers: " + e.getResponseHeaders());
      e.printStackTrace();
    }
  }
}
```

### Parameters

| Name | Type | Description  | Notes |
|------------- | ------------- | ------------- | -------------|
| **id** | **UUID**|  | |

### Return type

[**PostOutboundPayment200Response**](PostOutboundPayment200Response.md)

### Authorization

[ApiKey](../README.md#ApiKey)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
| **200** | Response for status 200 |  -  |

