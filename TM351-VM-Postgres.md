>Playing around with postgres in the distribution VM, there are three users: postgres, test and root.
 
There  will be the default postgres users (whatever they  are – so presumably postgres and root from your comment above) and test;  the sum total of the postgres customisation I did was this, given the lack of requests for any other sort of pre-configuration:

#---
sudo su - postgres <<EOF

createdb tm351test

psql -q -c "CREATE USER test PASSWORD 'test';" tm351test
psql -q -c "GRANT ALL PRIVILEGES ON DATABASE tm351test TO test;" tm351test

psql -q -c "CREATE ROLE root WITH SUPERUSER LOGIN;"

EOF
#---

Maybe I should have created the user as SUPERUSER. Hmm…

Within the VM, there are no users defined unless other (default) installations create them; everything is installed as root. (A real sysadmin would probably not be impressed…)

>As far as I can see, Steven uses only “test” in his notebooks.  (Is this correct?)
 
No idea

>Connecting to psql from the command line picks up “root” as the user – I presume it is using OS authentication?  The postgres password for root is, of course, hidden.

Yes – so I think you can run a command as root to create a new user using a command line command from a notebook code cell:

--
# -q quiet –c command
!psql -q -c "CREATE USER plinguser WITH PASSWORD 'easyone' SUPERUSER;" tm351test
--

And then you should be able to generate a connection as:

---
from sqlalchemy import create_engine
engine = create_engine("postgresql://plinguser:easyone@localhost:5432/tm351test")
---

and from that create new users from a code cell using the python psql wrapper:

--
from pandas import read_sql_query as psql
psql("CREATE USER nbuser WITH PASSWORD 'easyone' SUPERUSER",engine)
#Do it silently….
pass
--

The above psql doesn't return anthing which upsets the notebook – add pass to avoid the warning…

An out-of-notebook route would be to use the tty.js terminal – http:127.0.0.1:35182 – and then launch psql – you don't need a password.

root@tm351lts:~# psql tm351test                                                 
psql (9.3.10)                                                                   
Type "help" for help.                                                           
                                                                                
tm351test=# select current_user;                                                
 current_user                                                                   
--------------                                                                  
 root                                                                           
(1 row)                                                                         
                                                                                
tm351test=# select current_database();                                          
 current_database                                                               
------------------                                                              
 tm351test                                                                      
(1 row)                                                                         
                                                                                
tm351test=# \q                                                                  
root@tm351lts:~#


>Is there any reason why students shouldn’t be able to connect using either postgres or root (both of which are superusers) – in which case, would you happen to recall either of the passwords?

I think by default postgres doesn't set a password for the default user, and instead relies on the providing access based on user identity – so you get in as user postgres "for free" if you are user postgres. 

Command line calls from the notebook using ! execute as user: root
                                                 

I guess I should have created the test user as SUPERUSER rather than just granting priviliges over the database. But no–one shouted when we still had a chance to do anything about it in the build..

-- I agree that it could all have been included in the configuration, but I don't think it actually matters that much.  After all, it's only when you start thinking about managing multiple users and their privileges that you move into a world where things should be set up 'properly' with users like sysadmin and administrator, as well as separate DB and table owners; in itself, that is a learning point, and the way we are introducing it now means that we haven't obfuscated the SQL in the earlier parts with DB admin stuff.  root having superuser privileges should be sufficient, and it will actually allow the students to develop a security schema from scratch, unfettered by our pre-conceptions.
