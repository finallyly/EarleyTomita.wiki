Welcome to the EarleyTomita wiki!

This algorithm is implemented in C++.It's the EarleyTomita Algorithm usually used in NLP Task such as parsers. Here we' implement it for thai word check,that is,given a word to say if it is formally right or wrong.<br>
 The program work as this<br>
1. check out all the code<br>
2. sh make.sh <br>
3. sh run.sh<br>

make.sh contains the following code<br>

 g++ -g -Wall -gstabs+  test.cpp typedefs.h util.h util.cpp LoadGrammar.cpp Grammar.h  SimpleLR.h SimpleLR.cpp common.h common.cpp GraphStack.h GraphStack.cpp -o test <br>
run.sh contains the following code<br>
./test thai.check.toreview.txt  thai.result.txt lrinfo.txt    <br>
and the thai.result.txt is like this:<br>
ดี	1#right<br>
อาหาร	1#right<br>
ราชวงศ์	1#right<br>
บุคคล	1#right<br>
ราชินี	1#right<br>
ปากน้ำ	1#right<br>
สามารถ	1#right<br>
บ้านเกิดเมืองนอน	1#right <br>
นานา	1#right<br>
ประตูน้ำ	1#right<br>
เเละ	0#wrong<br>
ซื้	0#wrong<br>
ทรัฟเฟิ	0#wrong<br>
ซื้	0#wrong<br>
สัญา	0#wrong<br>

We're devoted to multi-languages' nlp solutions.<br> 
we're working for a free  multi-language keyboard "typany".<br> 
Right now it has supported the thai language, and we want to do it better.We welcome advice and information of any kind. <br>
IF you have any question or information, please feel free to contact me, or leave a message here.<br>
Here is the  keyborad's download URL https://play.google.com/store/apps/details?id=com.typany.ime  <br>