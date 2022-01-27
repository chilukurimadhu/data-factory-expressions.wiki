Welcome to the data-factory-expressions wiki!



@concat('select string_agg(column_name,','''',',','''',') from (select concat(concat(concat(concat(column_name,','''',',', '''','),data_type),case when CHARACTER_MAXIMUM_LENGTH is  null THEN ','''',' ','''', ' when CHARACTER_MAXIMUM_LENGTH=-1 then ','''',' ','''', ' else  concat(concat(','''','(','''',',CHARACTER_MAXIMUM_LENGTH),','''',')','''',')  END),case when is_nullable=','''','yes','''',' then  ','''',' null','''',' else ','''',' not null','''',' end) as column_name from information_schema.columns where table_name=','''','tblMSC_ProductionOrders','''',')a')
