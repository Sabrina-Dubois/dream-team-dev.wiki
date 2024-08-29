DATA DICTIONNARY

ENTITY : Dev-Profils

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| LastName        | Text    | 100                | yes         | REYNOLD                                 |
| FirstName       | Text    | 100                | yes         | Will                                    |
| Internal Number | Text    | 20                 | yes         | HUY6778887YY                            |
| Email           | Text    | 150                | yes         | will.reynold@bla.com                    |
| Description     | Text    | 5000               | no          | djvbl sdvb ldsbvlsdkbvklsd              |
| Picture         | Text    | 41                 | no          | cbcf-qsjbjqkfxnxvk-fbqd.jpg             |
| Linkedin        | Text    | 200                | no          | https://www.linkedin.com/in/will-reynold|

ENTITY : Technical-skills

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Name            | Text    | 100                | yes         | Java                                    |

ENTITY : Level-of-seniority

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Name            | Text    | 100                | yes         | Senior                                  |

ENTITY : Business-soft-skills

| Attribute       | Type    | Length/Precision   | Required    | Example                                 |
|:---------------:|:-------:|:------------------:|:-----------:|:---------------------------------------:|
| Name            | Text    | 100                | yes         | Team work                               |


### Modèle Conceptuel des Données (MCD)


![image](https://github.com/user-attachments/assets/253614e5-6bf4-4dee-a5be-59ef23f61dfb)

### Modèle Logique des Données Relationnel (MLD-R)

![image](https://github.com/user-attachments/assets/17445b6d-f9bc-4a02-901f-c03d3cbc83f5)
### SQL
````
```