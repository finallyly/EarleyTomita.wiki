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