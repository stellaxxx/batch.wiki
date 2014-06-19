* n개의 step을 항상 가져야 함.
* step은 각각 reader, processor, writer로 구성.
* step은 chunk level이나 task level로 수행 가능. (task는 쉽게 생각하면 프로시저 실행과 비슷하다고 보면 됨)
* job 내의 step들은 sequantial 하게 혹은 conditional 하게 구성 가능. 
* 기본으로 한 step이 실패하면 (exception 발생) 다음 step은 수행되지 않는다. (job stop)
* 이 부분에 대해서는 예외를 둘 수 있음 (skip exception, not rollback exception)
* conditional flow의 경우 step의 결과 status에 따라 다음 job을 구분할 수 있음. 

![conditional step flow](http://docs.spring.io/spring-batch/trunk/reference/html/images/conditional-flow.png)