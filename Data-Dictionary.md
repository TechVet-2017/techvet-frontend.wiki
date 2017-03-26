## Version History
[Version Policy](https://example.org)

| **Version** | **Date**   | **Description**                                            | **Responsable** |
| -----       | -----      | -----                                                      | -----           |
| 0.1         | 17/03/2017 | Document creation and adaptation                           | Adailson Santos  |
| 0.2         | 20/03/2017 | Adding necessary tables | Adailson Santos  |
| 0.4         | 22/03/2017 | Adding necessary tables | Adailson Santos  |
| 0.5         | 24/03/2017 | Adding necessary modifications | Adailson Santos  |
| 0.6         | 25/03/2017 | Doing cardinality relationships | Adailson Santos  |

To compose the necessary understanding of the people involved in the development with the members involved in the business context, the team sought to make a detailed glossary, playing the role of a data dictionary, a document that records data about the data - that is, metadata.

For this document we have the field, description, type, format, size and constraints of each column of a specific table.

As it is contained in the tables below:

### OWNER
**Table description**

This table store the owner data:

| **Fild** | **Description**    | **Tipe** | Format | Size | Restrictions |
| ----- | ----------    | ------ | ------ | ----- | ----------- |
| id_owner | Owner identify number     | Integer | -   | - | -|
| name_owner | First name of owner | Varchar | -  | 50  | Required  |
| last_name_owner | Last name of owner | Varchar | -  | 50  | Required  |
| phone_number | Phone number of the owner | Varchar | (61)99999-9999  | 14  | Required  |
| adress | Phone number of the owner | Varchar | (61)99999-9999  | 14  | Required  |

### PATIENT
**Table description**

This table store the owner data:

| **Fild** | **Description**    | **Tipe** | Format | Size | Restrictions |
| ----- | ----------    | ------ | ------ | ----- | ----------- |
| id_patient | Patient identify number     | Integer | -   | - | -|
| id_owner | Owner identify number     | Integer | -   | - | -|
| name_patient | name of patient | Varchar | -  | 50  | Required  |
| specie | Species of the animal (if the animal is canine or feline) | Integer | (0-canine, 1-feline)  | 1  | Specie can only be 0(canine) or 1(feline).  |
| breed | Animal’s breed | Varchar | -  | 20  | Required  |
| size | Animal's hand(G, M or P) | Char | (G-grande,M-médio, P-Pequeno) | 1  | Size can only be G (large), M (medium) or P (small).  |
| sex | Sex of the animal | Varchar | (61)99999-9999  | 14  | Required |
| birthday | birthday’s animal | Date | DD/MM/AAAA  | 12  | - |


