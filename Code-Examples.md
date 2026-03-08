# Basic Hello World Code
I cast message  
verbal_component * Hello World *  
I cast fireball  

# Hello World Code With Variables
strength roll * Hello World *  
I cast message  
verbal_component strength  
I cast fireball  

# Bag-Of-Holding (Arrays)
wisdom roll d4  
bag-of-holding bag1  
I put wisdom in bag1  
I put d12 in bag1  
I put * hi * in bag1  
strength roll  
count items in bag1  
show items in bag1  
I cast message   
material_component strength  
I cast fireball  


# Loop Example
bag-of-holding bag1  
duration d10 ~  
strength roll d20  
I put strength in bag1  
~  
show items in bag1  
I cast fireball  

# DC If Statements
I prepare an action d4 DC d4 <  
I cast message  
verbal_component * hi *   
\>  
I cast fireball  


