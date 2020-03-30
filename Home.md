*  @description:  a static method to execute this batch. 

GenericBatchClass.runNow( string Query,string OField, string OField);

Example :
   Query = 'SELECT  Id,Enterprise_Account_Status__c  FROM  Account where recordtype.Name = \'' + recName + '\'';
    OField = 'Enterprise_Account_Status__c';
    OField ='Bronze'; 

