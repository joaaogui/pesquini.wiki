# Class
 
* Does the parser with the file in the csv format.

# Method

* **def check_nil_ascii( text )**
 * Makes sure that there isn't empty ascii characters in the csv file.

* **def check_date( text )**
 * Checks the date. 

* **def import()** 
 * Imports the parser file.

* **def build_state( row_data )**
 * Builds the state. 

* **def build_sanction_type( row_data )**
 * Builds the sanction_type.

* **def build_enterprise( row_data )**
 * Builds the enterprise.

* **def build_sanction( row_data, sanction_type, state, enterprise )**
 * Builds the sanction.
    
* **def check_and_save( c )**
 * Checks and save the data from the file.

# Variable

* **enterprise**    
 * Stores the enterprise.

* **s**             
 * Stores the state.

* **s**             
 * Stores the sanction.

* **e**             
 * Stores the enterprise .
 
* **c**             
 * Stores all the data from the parser.

* **filename**    
 * Stores the .csv file.

* **sanction_type** 
 * Stores the sanction type.

* **state**         
 * Stores the state.

