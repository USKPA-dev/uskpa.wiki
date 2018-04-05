h1 Background
This page discusses what needs to be captured / associated to certificates.

h1 Certificate Fields

h2 Visible certificate fields

| Field|Type|Notes|
| ------------- | ------------- | ----- |
|USKPA Certificate Number|String|Non modifiable, Format:`US<number>`|
|AES Confirmation Number (ITN) |String |Format: `X<yyyy><dd><mo><number>` |
|Country of Origin  |Enumerated string |Need to get list from USKPA | 
|Date of Issue |Date | | 
|Date of Expiry|Date|
|Value in U.S.$|Currency|
|Exporter Name| String|Prepopulate from licensee|
|Exporter Address|String| Prepopulate from licensee|
|Number of Parcels|Integer|
|Carat Weight / Mass|Decimal|
|Ultimate Consignee Name|String|Allow selection from address book|
|Ultimate Consignee Address|String|Allow selection from address book|
|[Harmonized Commodity Code](https://www.foreign-trade.com/reference/hscode.htm)|Decimal|Should always contain `7102` (diamond)|

h2 Associated fields

| Field|Type|Action|Notes|
| ------------- | ------------- | ----- |----|
|Assignor|Username|Certficate assignment|Records which admin assigned this certificate|
|Licensee|Licensee|Certificate assignment|Records which licensee purchased this certificate|
|Date sold|Date|Certificate assignment|When did this certificate get sold (assigned to a licensee)|
|Paid by|Enumerated string|Certificate assignment|{`Cash, Credit, Check`} Is this really necessary?|
|Certificate status|Enumerated string|Certificate usage|Status of the certificate {`NULL, Assigned, Prepared, In-transit, Delivered, Voided`} a history of status should be kept|
|Date of status|Date|Certificate usage|When did a certificate enter this state?|
|Note|String|Certificate usage|Notes field.  Mandatory for Voided, optional for other states|
