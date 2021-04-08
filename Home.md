
![Tables](https://github.com/Aditya-Ghosh/Microservices_with_h2/blob/master/Untitled-1.png)
Tables
***

`Order 1 failed`
`Order 2 failed`
`Order 3 failed`

`All records read`

Cli output to user

***
            'stmt = conn.createStatement();`
            `String sql = "SELECT oid, cid, ticker, units FROM orders";`
            `ResultSet rs = stmt.executeQuery(sql);`

            `validation.validate(rs,conn);`
Passing result set to next service

***

            `if(balance>=price*units){`
                `System.out.println("Order "+oid+" successful");`
            `}`
            `else{`
                `System.out.println("Order "+oid+" failed");`
            `}`
basic logic for validation