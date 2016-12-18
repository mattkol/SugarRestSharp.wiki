## Basic Usage
This sample usage shows how to create a "Account" module entity collection data with linked modules (link "Contacts" module). For more request options make changes to the [request options](Request Options).

This implements the **_get_entry_list_** SugarCRM REST API method setting the **_link_name_to_fields_array_** parameter.

```cs
using SugarRestSharp;
using CustomModels;
using Newtonsoft.Json;

string url = "http://191.101.224.189/sugar/service/v4_1/rest.php";
string username = "will";
string password = "will";

var client = new SugarRestClient(url, username, password);

var request = new SugarRestRequest(RequestType.LinkedBulkRead);
request.Parameter = null;

request.Options.MaxResult = 5;

List<string> selectedFields = new List<string>();

selectedFields.Add(nameof(Account.Id));
selectedFields.Add(nameof(Account.Name));
selectedFields.Add(nameof(Account.Industry));
selectedFields.Add(nameof(Account.Website));
selectedFields.Add(nameof(Account.ShippingAddressCity));

request.Options.SelectFields = selectedFields;

Dictionary<object, List<string>> linkedListInfo = new Dictionary<object, List<string>>();

List<string> selectContactFields = new List<string>();
selectContactFields.Add(nameof(Contact.FirstName));
selectContactFields.Add(nameof(Contact.LastName));
selectContactFields.Add(nameof(Contact.Title));
selectContactFields.Add(nameof(Contact.Description));
selectContactFields.Add(nameof(Contact.PrimaryAddressPostalcode));

linkedListInfo[typeof(Contact)] = selectContactFields;

request.Options.LinkedModules = linkedListInfo;

SugarRestResponse response = client.Execute<Account>(request);
```

### Custom model
```cs 
using Newtonsoft.Json;
using SugarRestSharp.Models;
using System.Collections.Generic;

public class CustomAcccount2 : Account
{
    [JsonProperty(PropertyName = "contacts")]
    public virtual List<Contact> ContactLink { get; set; }

    [JsonProperty(PropertyName = "leads")]
    public virtual List<Lead> LeadLink { get; set; }

    [JsonProperty(PropertyName = "cases")]
    public virtual List<Case> CaseLink { get; set; }
}
```

### Response (Data)
```cs 
Data = null;

// Deserialize json data to custom object
List<CustomAcccount2> customAccounts = JsonConvert.DeserializeObject<List<CustomAcccount2>>(response.JData);
```

### Response (JData)
```cs 
[
  {
    "id": "1e0eec64-8cc6-58ff-57f1-58533731b145",
    "name": "New SugarRestSharp Acccount 1 10397",
    "industry": "Manufacturing",
    "website": "www.sugarrestsharp1.com",
    "shipping_address_city": "Los Angeles"
  },
  {
    "id": "2bacf683-bcd1-6ae1-6a30-584c08050635",
    "name": "New SugarRestSharp Acccount 10874",
    "industry": "Manufacturing",
    "website": "www.sugarrestsharp.com",
    "shipping_address_city": "Los Angeles"
  },
  {
    "id": "38c36bba-afa3-a742-f5db-585337c9dd7e",
    "name": "New SugarRestSharp Acccount 2 10397",
    "industry": "Fishing",
    "website": "www.sugarrestsharp2.com",
    "shipping_address_city": "New York"
  },
  {
    "id": "41b0798e-1735-dbdc-1968-5853374488d7",
    "name": "New SugarRestSharp Acccount 3 10397",
    "industry": "Finance",
    "website": "www.sugarrestsharp3.com",
    "shipping_address_city": "New Orlean"
  },
  {
    "id": "442b369b-b341-7f9e-9ab2-5853377c67d9",
    "name": "New SugarRestSharp Acccount 4 10397",
    "industry": "Computing",
    "website": "www.sugarrestsharp4.com",
    "shipping_address_city": "New Orlean"
  }
]
```

### Response (JsonRawRequest)
```cs 
{
  "resource": "",
  "parameters": [
    {
      "name": "method",
      "value": "get_entry_list",
      "type": "GetOrPost"
    },
    {
      "name": "input_type",
      "value": "json",
      "type": "GetOrPost"
    },
    {
      "name": "response_type",
      "value": "json",
      "type": "GetOrPost"
    },
    {
      "name": "rest_data",
      "value": "{\"session\":\"pel0h8vb8n98773o2smr4rgru1\",\"module_name\":\"Accounts\",\"query\":\"\",\"order_by\":\"\",\"offset\":0,\"select_fields\":[\"id\",\"name\",\"industry\",\"website\",\"shipping_address_city\"],\"link_name_to_fields_array\":[{\"name\":\"contacts\",\"value\":[\"first_name\",\"last_name\",\"title\",\"description\",\"primary_address_postalcode\"]}],\"max_results\":5,\"deleted\":0,\"favorites\":false}",
      "type": "GetOrPost"
    },
    {
      "name": "Accept",
      "value": "application\/json, application\/xml, text\/json, text\/x-json, text\/javascript, text\/xml",
      "type": "HttpHeader"
    }
  ],
  "method": "POST",
  "uri": "http:\/\/191.101.224.189\/sugar\/service\/v4_1\/rest.php"
}
```

### Response (JsonRawResponse)
```cs 
{
  "statusCode": 200,
  "content": "{\"result_count\":5,\"total_count\":\"58\",\"next_offset\":5,\"entry_list\":[{\"id\":\"1e0eec64-8cc6-58ff-57f1-58533731b145\",\"module_name\":\"Accounts\",\"name_value_list\":{\"id\":{\"name\":\"id\",\"value\":\"1e0eec64-8cc6-58ff-57f1-58533731b145\"},\"name\":{\"name\":\"name\",\"value\":\"New SugarRestSharp Acccount 1 10397\"},\"industry\":{\"name\":\"industry\",\"value\":\"Manufacturing\"},\"website\":{\"name\":\"website\",\"value\":\"www.sugarrestsharp1.com\"},\"shipping_address_city\":{\"name\":\"shipping_address_city\",\"value\":\"Los Angeles\"}}},{\"id\":\"2bacf683-bcd1-6ae1-6a30-584c08050635\",\"module_name\":\"Accounts\",\"name_value_list\":{\"id\":{\"name\":\"id\",\"value\":\"2bacf683-bcd1-6ae1-6a30-584c08050635\"},\"name\":{\"name\":\"name\",\"value\":\"New SugarRestSharp Acccount 10874\"},\"industry\":{\"name\":\"industry\",\"value\":\"Manufacturing\"},\"website\":{\"name\":\"website\",\"value\":\"www.sugarrestsharp.com\"},\"shipping_address_city\":{\"name\":\"shipping_address_city\",\"value\":\"Los Angeles\"}}},{\"id\":\"38c36bba-afa3-a742-f5db-585337c9dd7e\",\"module_name\":\"Accounts\",\"name_value_list\":{\"id\":{\"name\":\"id\",\"value\":\"38c36bba-afa3-a742-f5db-585337c9dd7e\"},\"name\":{\"name\":\"name\",\"value\":\"New SugarRestSharp Acccount 2 10397\"},\"industry\":{\"name\":\"industry\",\"value\":\"Fishing\"},\"website\":{\"name\":\"website\",\"value\":\"www.sugarrestsharp2.com\"},\"shipping_address_city\":{\"name\":\"shipping_address_city\",\"value\":\"New York\"}}},{\"id\":\"41b0798e-1735-dbdc-1968-5853374488d7\",\"module_name\":\"Accounts\",\"name_value_list\":{\"id\":{\"name\":\"id\",\"value\":\"41b0798e-1735-dbdc-1968-5853374488d7\"},\"name\":{\"name\":\"name\",\"value\":\"New SugarRestSharp Acccount 3 10397\"},\"industry\":{\"name\":\"industry\",\"value\":\"Finance\"},\"website\":{\"name\":\"website\",\"value\":\"www.sugarrestsharp3.com\"},\"shipping_address_city\":{\"name\":\"shipping_address_city\",\"value\":\"New Orlean\"}}},{\"id\":\"442b369b-b341-7f9e-9ab2-5853377c67d9\",\"module_name\":\"Accounts\",\"name_value_list\":{\"id\":{\"name\":\"id\",\"value\":\"442b369b-b341-7f9e-9ab2-5853377c67d9\"},\"name\":{\"name\":\"name\",\"value\":\"New SugarRestSharp Acccount 4 10397\"},\"industry\":{\"name\":\"industry\",\"value\":\"Computing\"},\"website\":{\"name\":\"website\",\"value\":\"www.sugarrestsharp4.com\"},\"shipping_address_city\":{\"name\":\"shipping_address_city\",\"value\":\"New Orlean\"}}}],\"relationship_list\":[{\"link_list\":[]},{\"link_list\":[]},{\"link_list\":[]},{\"link_list\":[]},{\"link_list\":[]}]}",
  "headers": [
    {
      "Name": "Pragma",
      "Value": "no-cache",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "Content-Length",
      "Value": "2266",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "Cache-Control",
      "Value": "no-store, no-cache, must-revalidate, post-check=0, pre-check=0",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "Content-Type",
      "Value": "application\/json; charset=UTF-8",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "Date",
      "Value": "Sun, 18 Dec 2016 04:11:00 GMT",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "Expires",
      "Value": "Thu, 19 Nov 1981 08:52:00 GMT",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "Set-Cookie",
      "Value": "PHPSESSID=pel0h8vb8n98773o2smr4rgru1; path=\/",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "Server",
      "Value": "Apache\/2.4.7 (Ubuntu)",
      "Type": 3,
      "ContentType": null
    },
    {
      "Name": "X-Powered-By",
      "Value": "PHP\/5.5.9-1ubuntu4.17",
      "Type": 3,
      "ContentType": null
    }
  ],
  "responseUri": "http:\/\/191.101.224.189\/sugar\/service\/v4_1\/rest.php",
  "errorMessage": null
}
```