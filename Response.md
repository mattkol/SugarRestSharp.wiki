SugarRestSharp request - SugarRestResponse [class](https://github.com/mattkol/SugarRestSharp/blob/master/SugarRestSharpSolution/SugarRestSharp/SugarRestResponse.cs) has the following properties:

| Property | Description | Comment |
| :---         |     :---      | :--- |
| Data   | Formatted data returned by RestSharp     | See more info below.    |
| JData   | Formatted json data returned by RestSharp     | This is same as "Data" but in json. It also has only values for selected fields if set in [Options](Options). |
| JsonRawRequest   | Raw json request as is sent to RestSharp     | This can be useful for diagnostic purposes.   |
| JsonRawResponse   | Raw json response as is returned from RestSharp     | This can be useful for diagnostic purposes and alternative deserialization.   |
| StatusCode   | Http status code returned by RestSharp or exception returned.     | Ok (200) is only valid status code.    |
| Error   | Formatted error returned from RestSharp or error in internal processing.     | The error model is of type [ErrorResponse](https://github.com/mattkol/SugarRestSharp/blob/master/SugarRestSharpSolution/SugarRestSharp/RestApiCalls/Responses/ErrorResponse.cs).   |

### Data Property Value
| Request Type | Value | Comment |
| :---         |     :---      | :--- |
| ReadById         |    Entity data     | Module entity data (e.g [Account](https://github.com/mattkol/SugarRestSharp/blob/master/SugarRestSharpSolution/SugarRestSharp/SugarCrmModels/Account.cs) object. |
| BulkRead         |    Id      | Module identifier string value. |