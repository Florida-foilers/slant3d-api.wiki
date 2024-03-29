According to the API notes, it looks like the request needs to look like this.  Check out the [JSON schema](https://github.com/Florida-foilers/slant3d-api/blob/main/schemas/slant3d-api-schema-order.json) for details.

```
{
    "email":  "",
    "phone":  "", 
    "name":  "",
    "orderNumber":  "", 
    "filename":  "",
    "fileURL":  "", 
    "bill_to_street_1": "", 
    "bill_to_street_2": "",
    "bill_to_street_3": "",
    "bill_to_city":  "",
    "bill_to_state":  "",
    "bill_to_zip":  "",
    "bill_to_country_as_iso": "US", 
    "bill_to_is_US_residential": "true",
    "ship_to_name": "",
    "ship_to_street_1":  "",
    "ship_to_street_2": "",
    "ship_to_street_3": "",
    "ship_to_city":  "",
    "ship_to_state": "",
    "ship_to_zip":  "",
    "ship_to_country_as_iso": "US",
    "ship_to_is_US_residential": "true", 
    "order_item_name":  "", 
    "order_quantity":  "",
    "order_image_url": "", 
    "order_sku":  "", 
    "order_item_color":  ""
}
```