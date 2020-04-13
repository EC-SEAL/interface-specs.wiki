Note: Currently this is not a full list as some session variables are captured in the [interface-specs YAML](https://github.com/EC-SEAL/interface-specs/blob/master/SEAL_Interfaces.yaml) and thus not specified here, such as dataSet, dataStore.

| Variable | Description | Set by   | Used by | Format | structure | Possible values |
| -------- |:-----------:|:---------|:--------| :-----:|:---------:| ----------------|
| authenticationSet | Stores the authenticated identity (eIDAS or eduGAIN)  | edugain-idp, eidas-idp-ms | apigw-client, derivation| String | attributeSet | - |
| ClientCallbackAddr | URL callback address to module that sent the front-channel API | dashboard, request-manager ms |edugain-idp, eidas-idp-ms, perseal, vc-issuer, link-service, derivation| String | URL|- || edugain-session| Identifier used to retrieve session on response from eduGAIN IdP | edugain-idp |edugain-idp| String | - |- |
| eidas-session| Identifier used to retrieve session on response from eIDAS IdP | eidas-idp-ms |eidas-idp-ms| String | - |- |
| derivation| Type of derivation requested | apigw-client |derivation| String | - |Null, UUID|
| PDS      | Type of Personal Data Store | apigw-client, request-manager | perseal | String | - |Null ,localMobile, remoteMobile, Browser, googleDrive, oneDrive |
| linking| Type of linking requested| apigw-client |link-service| String | - | Manual, Automatic|
| lnkReqID| linking Id used to query link request status| link-service |dashboard| String | - | - |
| linkRequest| Contains the linking request of 2 dataSets | apigw-client|link-service| String | https://github.com/EC-SEAL/interface-specs/blob/master/SEAL_Interfaces.yaml#L3339 | - |
| spRequestEP | The SPms end point that indicates the type of request received from the SP | SPms |request-manager| String | - | Null, auth_request, data_query |
| spRequestSource | If the source is identified in a variable in the query from the SP, this is indicated otherwise it is set as Discovery | SPms |request-manager| String | - | Discovery, PDS, uportSSIwallet, eIDAS, eduGAIN |
| ssiWallet| The wallet type requested | SPms, apigw-client |request-manager, vc-issuer| String | - | Null, uPort |