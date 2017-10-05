# Structures
The header byte determines what kind of message is being sent

[8 Bits]  
GET_PAGE = 1  
ADD_CTRL = 2  
UPDATE_CTRL = 3  
SET_CTRL = 4  

## GET PAGE
[8 Bits] GET_PAGE  
[8 Bits] Page Index  

## ADD CONTROL
[8 Bits] ADD_CTRL  
[8 Bits] Control ID  
[8 Bits] CONTROL_TYPE  
[16 Bits] X Coordinate  
[16 Bits] Y Coordinate  
[16 Bits] Control Width  
[16 Bits] Control Height  
[16 _Bytes_] Label  

## UPDATE/SET CONTROL
[8 Bits] UPDATE_CTRL or SET_CTRL  
[8 Bits] Page Index  
[8 Bits] Control ID  
[16 Bits] Data_Size in Bytes  
[Data_Size Bytes] Control Data  



