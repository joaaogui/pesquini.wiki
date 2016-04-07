
#Variables And Methods List

## Variables

### Model

#### User

* String login
*  String password_digest
*  String remeber_token
*  String type

#### State

* Integer code
* String name
* String abbreviation
* s: Receives abbreviation.
* states: Array of states.

#### Enterprise

* String cnpj
* String corporate_name
* Integer sanctions_count
* Float payments_sum

#### Payment

* String identifier
* String process_number
* Float initial_value
* Date sign_date
* Date start_date
* Date end_date
* Integer Enterprise_id

#### Sanction

* Date initial_date
* Date final_date
* String process_number
* String sanction_organ
* Integer enterprise_id
* Integer sanction_type_id
* Integer state_id

#### Sanction Type  

### Controller

#### Application Controller

##### Class
##### Methods
 
#### Enterprise Controller
#### Session Controller
#### Statistics Controller
#### User Controller
#### Welcome Controller
         


### Helpers

#### Application Helper
#### Session Helper

### Parser

#### Parser Cei Controller
#### Parser Controller    
#### Parser Payment Controller


### Model

#### Enterprise
#### User
#### Payment
#### Sanction Type

### Helper


#### Application Helper
#### Session Helper                          