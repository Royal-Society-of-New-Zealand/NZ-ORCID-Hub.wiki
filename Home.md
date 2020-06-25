# ![Hub logo](https://github.com/Royal-Society-of-New-Zealand/NZ-ORCID-Hub/blob/master/orcid_hub/static/images/ms-icon-70x70.png) Welcome to the NZ ORCID Hub wiki! [![Build Status](https://travis-ci.org/Royal-Society-of-New-Zealand/NZ-ORCID-Hub.svg?branch=master)](https://travis-ci.org/Royal-Society-of-New-Zealand/NZ-ORCID-Hub)[![Coverage Status](https://coveralls.io/repos/github/Royal-Society-of-New-Zealand/NZ-ORCID-Hub/badge.svg?branch=HEAD)](https://coveralls.io/github/Royal-Society-of-New-Zealand/NZ-ORCID-Hub?branch=HEAD)
This wiki is the main source of documentation for those thinking about running an instance of the NZ ORCID Hub. If you are a Hub user and/or think your organisation would benefit from the Hub, we recommend starting with the [Hub's website](https://www.royalsociety.org.nz/orcid-in-new-zealand/new-zealand-orcid-consortium/who-is-involved-with-the-new-zealand-orcid-consortium/new-zealand-orcid-hub/).

The NZ ORCID Hub is a multi-tenant web service that allows tenant ORCID member organisations to use their own ORCID API credentials to interact with the ORCID records of their researchers/staff/students/contributors to assert all parts of the ORCID record accessible via v3.0 of the ORCID API:
* authenticate ORCID iDs
* enable authenticated users to populate a NZ RS&T CV from their ORCID record
* enable admins to manage via form and batch using /activities/update scopes
  - assert V3.0 affiliations, i.e., education, qualifications, employment, distinction, membership, service, and invited position;
  - assert funding; works; research resources; and, 
  - manage peer review group ids and assert peer reviews
* enable admins to manage via form and batch using /person/update scopes
  - assert other names; country; keywords;
  - assert personal urls; and, personal identifiers
* enable admins to register webhooks to trigger whenever an ORCID record is updated, with notification available by traditional POST and/or email

The promise of the Hub is to enable any organisation with the ability to wrangle spreadsheets and email to make full use of their ORCID membership.
For more complex functions and to enable automation, the Hub exposes these functions via its own API

Several environments are public facing: for development https://dev.orcidhub.org.nz using Tuakiri test and ORCID sandbox, another for onboarding and UAT https://test.orcidhub.org.nz using Tuakiri production and ORCID sandbox, and finally, the production Hub https://orcidhub.org.nz.
