# Members specification

- A member of the association can log in with their abo.fi credentials
  1. Authentication is done against oldwww.abo.fi
  2. Log in screen: ​https://date-website.herokuapp.com/members/login/
- User can be given rights to various admin pages with group memberships


## Data model

### MEMBERSHP_TYPES

- FRESHMAN, 'Gulnäbb'
- ORDINARY_MEMBER, 'Ordinarie medlem'
- SUPPORTING_MEMBER, 'Stödjande medlem'
- SENIOR_MEMBER, 'Seniormedlem'

### Member

|Field name                  |Type                 |Attributes                                  |Description
|----------------------------|---------------------|---------------------------------------------|------
| username                   |CharField            |unique=True, max_length=20, blank=False      |
| email                      |EmailField           |unique=True, blank=True, null=True           |
| first_name                 |CharField            |max_length=30, blank=True                    |
| last_name                  |CharField            |max_length=30, blank=True                    |
| phone                      |CharField            |max_length=30, blank=True                    |
| address                    |CharField            |max_length=50, blank=True                    |
| zip_code                   |CharField            |max_length=5, blank=True                     |
| city                       |CharField            |max_length=30, blank=True                    |
| country                    |CharField            |max_length=30, default='Finland', blank=True)|
| membership_type            |IntegerField         |[MEMBERSHP_TYPES](#membership_types), default=FRESHMAN|
| is_active                  |BooleanField         |default=True                                 |
