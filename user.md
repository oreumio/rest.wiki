
## 시스템 사용자 설정

META-INF/spring/security-spring.xml

user-service 엘러먼트의 user 엘러먼트의 내용을 변경하거나, 엘러먼트를 추가 또는 삭제하면 됩니다.

    <authentication-manager alias="authenticationManager">
        <authentication-provider>
            <user-service>
                <user name="sa@localhost:8083" password="letmein" authorities="ROLE_SA" />
            </user-service>
        </authentication-provider>

        <authentication-provider user-service-ref="myUserDetailsService"/>
    </authentication-manager>

## 고객, 그룹, 보통 사용자 추가

샘플인 index.jsp 의 내용을 참고

