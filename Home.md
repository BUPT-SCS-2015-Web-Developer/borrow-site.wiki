# 数据库说明
## table:borrow_info    记录学生的租借信息    
+ pk_id:自增id    
+ site_id:租借场地的id    
+ date：选择将要租借的日期    
+ period：租借的时间段，共4个时间段（9-11，11-13，13-15，15-17）数据库中应记录为（'0','1','2','3'）    
+ borrow_id:租借的用户的易班id    
    
    
## table:site_info    记录场地信息    
+ site_id:场地id 自增    
+ name：场地名字
   
