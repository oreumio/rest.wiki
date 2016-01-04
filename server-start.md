
## 오름아이오 API 서버의 실행 방법

War 로 패키징 되어 있는 파일을 사용하여 실행하면 됩니다.

실행환경을 반영하기 위해서 설정을 변경할 필요가 있으면, 다운로드한 war 파일을 풀어서, 변경이 필요한 파일을 손봅니다.

※ 전제조건으로 RDBMS와 MQ(ActiveMQ) 를 실행시켜야 합니다.

[ActiveMQ](http://activemq.apache.org/activemq-5121-release.html) 다운로드 페이지에서 바이너리 파일을 다운받아서 실행합니다.

    $ bin/activemq start

### ActiveMQ 접속 설정

WEB-INF/classes/activemq-standalone.properties

※ 같은 노드에서 운용되는 경우, 설정을 변경할 필요가 없습니다.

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

