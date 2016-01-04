## 오름아이오 메일 서버

오름 아이오 메일 서버는 다음과 같은 기능을 제공합니다.

메일 작성, 발신, 수신, 조직, 검색, 조회 등의 메일 관련 기본 기능은 물론, 발신한 메일을 추적하는 기능을 제공합니다.

사용자 관리에 있어서는, 
* 고객이 사용자를 그룹화하여 그룹 쿼타 등의 그룹 정책을 구사할 수 있습니다.
* 그룹관리자가, 그룹의 서명, 사용자 상태 및 쿼타, 수발신 관련 정책 등을 관리할 수 있습니다.
* 다수의 조직내 사용자에게 메일을 발신할 때, 메일 주소의 단순화를 위해서, 구성원을 다양한 방법으로 서브그룹으로 조직하는 사용자 조직 기능을 제공합니다. 사용자 조직 단위는 대표 메일 주소를 제공하여, 구성원들에게 하나의 주소로 메일을 발송할 수 있습니다.


## 서버의 실행 방법

War 로 패키징 되어 있는 파일을 사용하여 실행하면 됩니다.

실행환경을 반영하기 위해서 설정을 변경할 필요가 있으면, 다운로드한 war 파일을 풀어서, 변경이 필요한 파일을 손봅니다.

※ 전제조건으로 RDBMS와 MQ(ActiveMQ) 를 실행시켜야 합니다.

-- 참고: Apache ActiveMQ(v 5.12.0) 실행

activemq.apache.org 에서 실행파일을 다운받아서 실행합니다.

    $ bin/activemq start

### 데이터베이스 접속 설정

WEB-INF/classes/james-database.properties: 데이터베이스 접속 정보

### 데이터베이스 초기화

WEB-INF/classes/META-INF/persistence.xml: JPA 영속성 설정

create 로 되어 있는 hibernate.hbm2ddl.auto 속성을 살려서 기동하면 DDL 실행에 의해서 데이터베이스를 초기화할 수 있습니다.

※ 두 번째 실행할 때는 hibernate.hbm2ddl.auto 속성을 코멘트로 만들어야 데이터베이스 초기화를 막을 수 있습니다.

        <properties>
            <!-- property name="hibernate.hbm2ddl.auto" value="create"/ -->
        </properties>

### 서버 로깅 설정

WEB-INF/classes/logback.xml

