AWS DynamoDB

1.  Create a Table:

    a.  Go to dashboard

    b.  Click on create table button

    c.  Enter the name of the table

    d.  Enter the partition key and its data type

    e.  (Optional)Enter the sort key and its data type

    f.  Then In table settings:

        i.  There are two options

            1.  Default Settings

            2.  Customized Settings

        ii. In Default Settings:

            1.  Table Class: Defines the storage pricing model (By
                > default: DynamoDB Standard)

            2.  Capacity Mode:

                a.  On demand:No need to set read/write capacity , pay
                    > per request (By default)

                b.  Provisional:Need to set the read/write capacity,
                    > autoscaling is there,Pay for provision capacity

            3.  Maximum read capacity units: NILL(Because of On demand)

            4.  Maximum write capacity units: NILL(Because of On demand)

            5.  Local Secondary Index: NILL (Can't edit after creation)

            6.  Global Secondary Index:NILL (Can edit after creation)

            7.  Encryption Key Management:

                a.  AWS owned key:Key completely managed by AWS ,
                    > free(By default)

                b.  AWS managed key (KMS key):AWS creates and manages
                    > this key, visible in KMS that is Amazon key
                    > management service, pay for the key

                c.  Customer managed key (CMK):Key is created and
                    > controlled by us,full control but extra cost.

            8.  Deletion Protection: OFF(by default)When enabled, you
                > cannot delete the table unless you first turn off
                > deletion protection.

            9.  Resource Based Policy:Not active (by default)When You
                > want another AWS account to query your DynamoDB
                > table.\
                > Instead of giving them IAM role in your account, you
                > attach a resource policy to the table allowing their
                > account access. Or for allowing any service access

        iii. Customized Settings:

             1.  Table Class:

                 a.  DynamoDB Standard: Higher cost for Storage but
                     > lower cost for read/write request.

                 b.  DynamoDB Standard IA: Lower cost for storage but
                     > higher for read/write request

             2.  Read/Write Capacity Settings:

                 a.  On Demand:

                     i.  Maximum table throughput: When On demand is on
                         > : Defines the max upper limit for read /
                         > write per second.

                 b.  Provisioned:specify how much read and write
                     > capacity your table can handle

                     i.  Read Capacity:

                         1.  Auto Scaling: On

                         2.  Minimum capacity units: Minimum number of
                             > read units, dynamodb will allocate for
                             > table

                         3.  Max capacity units: Max number of units

                         4.  Target Utilization:70%(by default) tries to
                             > maintain usage around 70% of provisioned
                             > capacity

                     ii. Write Capacity:

                         1.  Same as above

                     iii. Warm Throughput:currently available RCUs/WCUs
                          > for immediate use.

                     iv. Secondary Index:

                         1.  Create Local Index:Optional : Can't edit
                             > after creation

                         2.  Create Global Index:Can create anytime

                     v.  Encryption: Same as Default setting

                     vi. Deletion Protection: OFF (By default)

Then click on create a table.

2.  In explore items:

    a.  Select the table

    b.  Add items

    c.  Add the values for partition key and optional other values

    d.  Click on add items

    e.  Can scan or query using attributes

    f.  Can apply Filters that is conditions

3.  Use of PartiQL Editor:

    a.  Queries to use:

        i.  SELECT \* from table_name;

        ii. INSERT INTO table_name VALUE {'PRN':'23610081',\...};

        iii. Use of Secondary Index:\
             > SELECT \* from "table_name"."Index_name"

> WHERE sort_key = "Value" ;
