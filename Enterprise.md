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

    **String cnpj**

    **String corporate_name**
    **Integer sanctions_count**
    **Float payments_sum**
    **sanction**    # Variable that keeps the sanction type data.
    **payment **    # Variable that keeps the payment type data.
    **enterprise_group**    # Variable that keeps the enterprise data.
    **s**             # Variable that keeps the sanction new created.
    **e**             # Variable that keeps the enterprise new created.

