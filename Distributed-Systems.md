* **Strict Serializability**: This is the combination of **Serializability** (transactions appear to execute in some sequential order) and **Linearizability** (that order must respect real-time precedence). If transaction A finishes before transaction B starts, B must see the effects of A.

<img width="1054" height="1093" alt="image" src="https://github.com/user-attachments/assets/6edace69-cd1b-4dd5-987e-81d505a70dd4" />
