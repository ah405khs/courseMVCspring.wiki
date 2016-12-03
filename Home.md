Welcome to the courseMVCspring wiki!

1.  학사 관리 프로그램.
내가 지금까지 수강한 과목들을 db에 추가하였다.(registedcourse)

그 추가한 data들을 spring framework와 연동하여 tomcat으로 출력할 수 있게 하였다.

학년/학기별 이수 총 학점은 
select year, term, sum(credit) from registedcourse group by year,term
사용

구분별 이수 학점은 
select division,sum(credit) from registedcourse group by division
사용

2. 수강신청을 하고 수강신청한 과목을 보여주기 위해 또 다른 db생성(newapply)

