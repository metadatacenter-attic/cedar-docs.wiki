## The Workflow

> NOTE: Activate Python 3.4 by typing the command `$ source activate py34` in the target server

#### 1. Create a MongoDB backup.
Go to cedar-util module (`goutil`) and switch the directory to `script/mongodb` where you will find a script called `mongo-rename.py`. Follow the instruction below:

```
(py34) $ python mongo-rename.py

Please choose an option:
1. List my MongoDB databases
2. Create a copy of an existing database
3. Swap the content of two databases
4. Exit

>> 2

Enter the name of the DB that you want to copy:
>> cedar

Enter the name of the new database (copy of 'cedar'):
>> cedar-old_4_30_2018

Please choose an option:
1. List my MongoDB databases
2. Create a copy of an existing database
3. Swap the content of two databases
4. Exit

>> 4
```

#### 2. Run the `cedar-validator.py` to get the list of invalid resources.

```
(py34) $ pwd
/srv/cedar/cedar-util/scripts
(py34) $ python cedar-validator.py -s staging -t template --mongodb-connection="(a)" --validation-apikey="(b)" --input-mongodb=cedar > /tmp/template-validator.log
```
The CEDAR developers should be able to find the input argument (a) and (b) in the team internal documentation.