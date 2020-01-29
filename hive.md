
# hiveserver2
https://cwiki.apache.org/confluence/display/Hive/HiveServer2+Overview

## Introduction 
HiveServer2(HS2)는 클라이언트가 하이브에 쿼리를 실행하게 해주는 서비스입니다. HiveServer2는 지원이 중단된(deprecated) HiveServer1의 후계자입니다. HS2는 multi-client concurrency 와 인증을 지원합니다. 또한 JDBC와 ODBC 같은 openAPI 클라이언트에 대한 더 나은 지원을 제공합니다.
HS2는 하나의 프로세스로서, Thrift 기반의 하이브 서버(TCP 혹은 HTTP)와 웹UI를 위한 Jetty 웹서버를 포함한 복합서비스로 구동합니다. 

## HS2 Architecture
하이브 쿼리를 제공하는 thrift 기반의 하이브 서비스는 HS2의 핵심입니다. thrift는 이종간 플랫폼서비스 구축을 위한 RPC 프레임워크입니다. thrit는 서버, Transport, Protocol, Processor 의 4개 계층으로 구성되어있습니다. 



### 유용한 링크

[하이브 아키텍쳐](https://cwiki.apache.org/confluence/display/Hive/Design#Design-Compiler)