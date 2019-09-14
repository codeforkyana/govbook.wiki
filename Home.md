# GovBook
The GovBook is meant to be a listing of all public agencies in Kentucky with contact info for the main points of contact for each agency.

This project is based on [The Chicago Reporter's GovBook](https://govbook.chicagoreporter.com/en/).

# Data
All of the data from the site comes from a single file stored in comma separated values (CSV) format.
The file is here:
https://github.com/codeforkyana/govbook/blob/master/data/downloads/contacts.csv

We encourage anyone who wants to help to send us additional information.

Because the original site was based on a file from the Illinois Comptroller's office, it has a set of predefined fields that may or may not make sense for Kentucky. A couple of open questions are: 1) can we get data from one or more government agencies to populate this site; and 2) are these the right fields for Kentucky agencies?

The file format is broken down into these main sections, with the following fields:

## File format
### Basic agency info
| Field | Description |
|---|---|
| County | The county the agency is in |
| UnitName | The name of the agency (e.g. Louisville, Jefferson County Attorney)  |
| Description | Description (e.g. City, Housing Authority, School District) |
| Code | NA  |
| Address | The address of the agency  |
| State | The state the agency is in (should be KY)  |
| FirstName | The first name of the main point of contact  |
| LastName | The last name of the main point of contact  |
| Title | The title of the main point of contact  |
| Phone | The phone number of the main point of contact  |
| Ext |  The phone extension of the main point of contact |
| Fax | The fax number of the main point of contact  |
| Email_GOV | The email of the main point of contact  |

### Agency chief executive info
| Field | Description |
|---|---|
| CEOFName | The first name of the CEO of the agency |
| CEOLName | The last name of the CEO of the agency |
| CEOTitle | The title of the CEO of the agency (e.g. Mayor, President, Chairperson) |
| CEOAddr | The address of the CEO of the agency  |
| CEOCity | The city of the CEO of the agency  |
| CEOState | The state of the CEO of the agency  |
| CEOZIP | The ZIP of the CEO of the agency  |
| CEOPhone | The phone number of the CEO of the agency  |
| CEOExt |  The phone extension of the CEO of the agency  |
| CEOFax | The fax number o the CEO of the agency  |
| CEOEmail | The email of the CEO of the agency  |

### Agency chief financial officer info
| Field | Description |
|---|---|
| CFOFName | The first name of the CFO of the agency |
| CFOLName | The last name of the CFO of the agency |
| CFOTitle | The title of the CFO of the agency (e.g. Mayor, President, Chairperson) |
| CFOAddr | The address of the CFO of the agency  |
| CFOCity | The city of the CFO of the agency  |
| CFOState | The state of the CFO of the agency  |
| CFOZIP | The ZIP of the CFO of the agency  |
| CFOPhone | The phone number of the CFO of the agency  |
| CFOExt |  The phone extension of the CFO of the agency  |
| CFOFax | The fax number o the CFO of the agency  |
| CFOEmail | The email of the CFO of the agency  |

### Agency purchasing agent info
| Field | Description |
|---|---|
| PAFName | The first name of the purchasing agent of the agency |
| PALName | The last name of the purchasing agent of the agency |
| PATitle | The title of the purchasing agent of the agency (e.g. Mayor, President, Chairperson) |
| PAAddr | The address of the purchasing agent of the agency  |
| PACity | The city of the purchasing agent of the agency  |
| PAState | The state of the purchasing agent of the agency  |
| PAZIP | The ZIP of the purchasing agent of the agency  |
| PAPhone | The phone number of the purchasing agent of the agency  |
| PAExt |  The phone extension of the purchasing agent of the agency  |
| PAFax | The fax number o the purchasing agent of the agency  |
| PAEmail | The email of the purchasing agent of the agency  |

### Agency tax incriment financing district administrator info
| Field | Description |
|---|---|
| TIFFName | The first name of the TIF administrator of the agency |
| TIFLName | The last name of the TIF administrator of the agency |
| TIFTitle | The title of the TIF administrator of the agency (e.g. Mayor, President, Chairperson) |
| TIFAddr | The address of the TIF administrator of the agency  |
| TIFCity | The city of the TIF administrator of the agency  |
| TIFState | The state of the TIF administrator of the agency  |
| TIFZIP | The ZIP of the TIF administrator of the agency  |
| TIFPhone | The phone number of the TIF administrator of the agency  |
| TIFExt |  The phone extension of the TIF administrator of the agency  |
| TIFFax | The fax number o the TIF administrator of the agency  |
| TIFEmail | The email of the TIF administrator of the agency  |

### Agency open records administrator info
| Field | Description |
|---|---|
| FOIAFName | The first name of the FOIA agent of the agency |
| FOIALName | The last name of the FOIA agent of the agency |
| FOIATitle | The title of the FOIA agent of the agency (e.g. Mayor, President, Chairperson) |
| FOIAAddr | The address of the FOIA agent of the agency  |
| FOIACity | The city of the FOIA agent of the agency  |
| FOIAState | The state of the FOIA agent of the agency  |
| FOIAZIP | The ZIP of the FOIA agent of the agency  |
| FOIAPhone | The phone number of the FOIA agent of the agency  |
| FOIAExt |  The phone extension of the FOIA agent of the agency  |
| FOIAFax | The fax number o the FOIA agent of the agency  |
| FOIAEmail | The email of the FOIA agent of the agency  |

### Submitting changes
If you would like to submit additional data, please either:
1. Submit a new pull request containing the changes (if you're comfortable with git/GitHub), or
2. Create a [new issue](https://github.com/codeforkyana/govbook/issues/new) and upload a CSV with your changes to the issue