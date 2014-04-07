== http://jolbox.com/[BoneCP]

=== Maven dependency

[source,xml]
----
<dependency>
	<groupId>com.vladmihalcea</groupId>
	<artifactId>flexy-bonecp</artifactId>
	<version>${flexy-pool.version}</version>
</dependency>
----

=== Data Source Specific Configuration

[source,xml]
----
<bean id="poolingDataSource" class="com.jolbox.bonecp.BoneCPDataSource" destroy-method="close">
	<property name="driverClass" value="${jdbc.driverClassName}" />
	<property name="jdbcUrl" value="${jdbc.url}" />
	<property name="username" value="${jdbc.username}" />
	<property name="password" value="${jdbc.password}" />
	<property name="maxConnectionsPerPartition" value="3"/>
	<property name="partitionCount" value="1"/>
	<property name="connectionTimeoutInMs" value="1000"/>
</bean>
----
==== Spring Java-Bean Configuration

[source,java]
----
@org.springframework.context.annotation.Configuration
public class FlexyPoolConfiguration {

    @Autowired
    private BoneCPDataSource poolingDataSource;

    @Value("${flexy.pool.uniqueId}")
    private String uniqueId;

    @Bean
    public Configuration<BoneCPDataSource> configuration() {
        return new Configuration.Builder<BoneCPDataSource>(
                uniqueId,
                poolingDataSource,
                CodahaleMetrics.FACTORY,
                BoneCPDataSourcePoolAdapter.FACTORY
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
        <constructor-arg value="#{ T(com.vladmihalcea.flexypool.adaptor.BoneCPDataSourcePoolAdapter).FACTORY }"/>
    </bean>

<bean id="configuration" factory-bean="configurationBuilder" factory-method="build"/>
----