### Result Screens  

While transferring gitlab(HYU server) to github,  
overall wiki pages and images were gone. (not my fault) 😭 [check here...](http://cs.hanyang.ac.kr/board/info_board.php?ptype=view&idx=29010&page=1&code=notice&searchopt=subject&searchkey=git)  

This program is useful in sequential insertion process.<br>
Using small size input ( 2^10 ) buffer size has no problem above 16 <br>

middle size set. { x-axis : buffer size | y-axis : execution time ( min ) } <br>
![image](/uploads/6d28fb60230a21d4ccf05667a96a2728/image.png)

buffer size 20 ( it covers small size test)<br>
![image](/uploads/ecf6c88f4db000442159fdb65822f148/image.png)
Using middle size input ( 2^15 ) buffer size has to be more than 120 <br>
-x- later this problem will be solved.<br>
with different size of buffer,following graph shows performance of each case.<br>

buffer size 160 ( it covers large set test )<br>
![image](/uploads/2d6447d3c9a56f89ba368e754e9f18a3/image.png)

buffer size 300 (large set test took a long time. it would have been succeed) <br>
![image](/uploads/c4d08aa276efdf9dce1cdb42d7ee142b/image.png)

buffer size 320 ( large set test took a long time. it would have been succeed )<br>
![image](/uploads/3c910bd448329d512dbc3de36c3d94a8/image.png)

buffer size 4000 ( it shows higher-performance than any other in medium test, but not for large test than size-320)<br>
![image](/uploads/5b4c233c4053677a37d6f5981b1c1079/image.png) <br> 
