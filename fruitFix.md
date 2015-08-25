File: 'fruitFix.lua'  
Author: Dirk Peeters  
CopyRight: Dirk Peeters  
  
FruitFix is a script for Giants Farming Simulator 2015.  
The script modifies 'Fillable.lua' from Giants.  
***
#### orginal code from Giants:  
-------------------------  
if Fillable.NUM_FILLTYPES >= 64 then  
            print("Error: Fillable.registerFillType too many fill types. Only 64 fill types are supported");  
            return;
       end; 
 
-------------------------  
###### We changed:  
-------------------------  
-- we add to Fillable MAX_NUM_FILLTYPES  
Fillable.MAX_NUM_FILLTYPES = 130; -- change this number to suit your needs, default is 64  
  
if Fillable.NUM_FILLTYPES >= Fillable.MAX_NUM_FILLTYPES then -- this line is modified  
            print("Error: Fillable.registerFillType too many fill types. Only " ..tostring(Fillable.MAX_NUM_FILLTYPES) .." fill types are supported");  
            return;  
end;  
