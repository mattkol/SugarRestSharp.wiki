## Basic Usage
This sample usage shows how to create a "Bugs" module entity data. For more request options make changes to the [request options](Request Options).

This implements the **_set_entry_** SugarCRM REST API method.

```cs


```

### Custom model
```cs 
using Newtonsoft.Json;
using SugarRestSharp.Models;
using System.Collections.Generic;

public class CustomAcccount : Account
{
    [JsonProperty(PropertyName = "contacts")]
    public virtual List<Contact> ContactLink { get; set; }
}
```

### Response (Data)
```cs 
Data = null

// Deserialize json data to custom object
List<CustomAcccount> customAccounts = JsonConvert.DeserializeObject<List<CustomAcccount>>(response.JData);
```

### Response (JData)
```cs 
string createdBugId = (string)response.Data;
```

### Response (JsonRawRequest)
```cs 
string createdBugId = (string)response.Data;
```

### Response (JsonRawResponse)
```cs 
string createdBugId = (string)response.Data;
```