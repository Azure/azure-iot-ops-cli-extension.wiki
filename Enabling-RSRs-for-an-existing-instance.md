Use the following command to create resource sync rules against existing instances prior to us supporting it in our first-class tooling.
 
Replace `{{ placeholder }}` with the respective value (sub Id, RG name, CL name, desired RSR name etc).
 
```bash
az rest --url /subscriptions/{{subscription}}/resourceGroups/{{resourceGroup}}/providers/Microsoft.ExtendedLocation/customLocations/{{customLocation}}/resourceSyncRules/{{resourceSyncRuleName}}?api-version=2021-08-31-preview --method PUT --body "@rsr_body.json"
```


For the `--body` value, the syntax is `@/path/to/file.json` containing the following content, again replace `{{ placeholder }}` with the proper value:


Device Registry rule
```json
{
    "location": "{{custom location region}}",
    "properties": {
        "targetResourceGroup": "/subscriptions/{{subscription}}/resourceGroups/{{resourceGroup}}",
        "priority": 200,
        "selector": {
            "matchLabels": {
                "management.azure.com/provider-name": "Microsoft.DeviceRegistry"
            }
        }
    }
}
```
 
 
Instance rule
```json
{
    "location": "{{custom location region}}",
    "properties": {
        "targetResourceGroup": "/subscriptions/{{subscription}}/resourceGroups/{{resourceGroup}}",
        "priority": 400,
        "selector": {
            "matchLabels": {
                "management.azure.com/provider-name": "microsoft.iotoperations"
            }
        }
    }
}
```