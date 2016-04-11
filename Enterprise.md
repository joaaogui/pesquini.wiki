# Class

* It's the class that informs all the details on enterprises

# Methods

* **def last_sanction**
 * Method that informs the last sanctions suffered from the enterprise.

* **def last_payment**
 * Method that informs the last payment received.
  
* **def payment_after_sanction?**
 * Method that tells if there were ant payments after a sanction. 
    
* **def refresh!** 
 * Method that refresh the enterprises searched by _CNPJ_.
    
* **def self.enterprise_position(enterprise)**
 * Method that organizes the companies position accordingly to the amount of sanctions suffered. 

* **def self.most_sanctioned_ranking**  
 * Method that shows that the most sanctioned companies.


# Variables

* **String cnpj**
 * Keeps the _CNPJ_ of the enterprise.

* **String corporate_name**
 * Stores the Corporate Name of the enterprise.

* **Integer sanctions_count**
 * Stores the number of sanctions of the enterprise.

* **Float payments_sum**
 * Stores the sum of payments received by the enterprise.

* **sanction**    
 * Stores the sanctions relationated to each enterprise.

* **payment**  
 * Stores the payments.

* **enterprise_group**  
 * Stores the enterprises group.

* **s**
 * Stores the sanctions created.

* **e**             
 * Stores the enterprises created.


