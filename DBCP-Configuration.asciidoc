== http://commons.apache.org/proper/commons-dbcp/[Apache DBCP]

=== Maven dependency

[source,xml]
----
<dependency>
	<groupId>com.vladmihalcea</groupId>
	<artifactId>flexy-dbcp</artifactId>
	<version>${flexy-pool.version}</version>
</dependency>
----

=== Data Source Specific Configuration

[source,xml]
----
<bean id="poolingDataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
	<property name="driverClassName" value="${jdbc.driverClassName}" />
	<property name="url" value="${jdbc.url}" />
	<property name="username" value="${jdbc.username}" />
	<property name="password" value="${jdbc.password}" />
	<property name="maxActive" value="3"/>
	<property name="maxWait" value="1000"/>
</bean>
----
==== Spring Java-Bean Configuration

[source,java]
----
@org.springframework.context.annotation.Configuration
public class FlexyPoolConfiguration {

    @Autowired
    private BasicDataSource poolingDataSource;

    @Value("${flexy.pool.uniqueId}")
    private String uniqueId;

    @Bean
    public Configuration<BasicDataSource> configuration() {
        return new Configuration.Builder<BasicDataSource>(
                uniqueId,
                poolingDataSource,
                CodahaleMetrics.FACTORY,
                BasicDataSourcePoolAdapter.FACTORY
        ).build();
    }
}
----
==== Spring XML Configuration
[source,xml]
----
<bean id="configurationBuilder" class="com.vladmihalcea.flexypool.config.Configuration$Builder">
	<constructor-arg value="uniqueId"/>
	<constructor-arg ref="poolingDataSource"/>
	<constructor-arg value="#{ T(com.vladmihalcea.flexypool.metric.codahale.CodahaleMetrics).FACTORY }"/>
	<constructor-arg value="#{ T(com.vladmihalcea.flexypool.adaptor.BasicDataSourcePoolAdapter).FACTORY }"/>
</bean>

<bean id="configuration" factory-bean="configurationBuilder" factory-method="build"/>
----