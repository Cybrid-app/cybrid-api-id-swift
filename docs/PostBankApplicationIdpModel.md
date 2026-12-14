# PostBankApplicationIdpModel

## Properties
Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** | Name for the bank application. | 
**bankGuid** | **String** | Bank guid the application is associated to; required for organization tokens, ignored for bank tokens. | [optional] 
**expiresAt** | **Date** | ISO8601 datetime the application expires at; must be in the future. | 
**ipAllowlist** | **[String]** | List of public IPv4 addresses or CIDR ranges to allowlist for API access. Required for production keys holding a fund-moving scope (trades, transfers, plans or executions). | [optional] 
**scopes** | **Set<String>** | Scopes the application holds; defaults to every scope of a bank application. Cannot be changed after creation. Access tokens for the application can request only these scopes. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


