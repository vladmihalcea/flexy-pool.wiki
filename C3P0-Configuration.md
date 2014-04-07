== http://www.mchange.com/projects/c3p0/[C3P0]

=== Maven dependency

[source,xml]
----
<dependency>
	<groupId>com.vladmihalcea</groupId>
	<artifactId>flexy-c3p0</artifactId>
	<version>${flexy-pool.version}</version>
</dependency>
----

=== Data Source Specific Configuration

[source,xml]
----
<bean id="poolingDataSource" class="com.mchange.v2.c3p0.ComboPooledDataSource" destroy-method="close">
	<property name="driverClass" value="${jdbc.driverClassName}" />
	<property name="jdbcUrl" value="${jdbc.url}" />
	<property name="user" value="${jdbc.username}" />
	<property name="password" value="${jdbc.password}" />
	<property name="maxPoolSize" value="3"/>
	<property name="checkoutTimeout" value="1000"/>
</bean>
----
==== Spring Java-Bean Configuration

[source,java]
----
@org.springframework.context.annotation.Configuration
public class FlexyPoolConfiguration {

    @Autowired
    private ComboPooledDataSource poolingDataSource;

    @Value("${flexy.pool.uniqueId}")
    private String uniqueId;

    @Bean
    public Configuration<ComboPooledDataSource> configuration() {
        return new Configuration.Builder<ComboPooledDataSource>(
                uniqueId,
                poolingDataSource,
                CodahaleMetrics.FACTORY,
                C3P0PoolAdapter.FACTORY
        ).build();
    }

    @Bean(initMethod = "start", destroyMethod = "stop")
    public FlexyPoolDataSource dataSource() {
        Configuration<ComboPooledDataSource> configuration = configuration();
        return new FlexyPoolDataSource<ComboPooledDataSource>(configuration,
                new IncrementPoolOnTimeoutConnectionAcquiringStrategy.Factory(5),
                new RetryConnectionAcquiringStrategy.Factory(2)
        );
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
	<constructor-arg value="#{ T(com.vladmihalcea.flexypool.adaptor.C3P0PoolAdapter).FACTORY }"/>
</bean>

<bean id="configuration" factory-bean="configurationBuilder" factory-method="build"/>

<bean id="dataSource" class="com.vladmihalcea.flexypool.FlexyPoolDataSource" init-method="start" destroy-method="stop">
	<constructor-arg ref="configuration"/>
	<constructor-arg>
		<array>
			<bean class="com.vladmihalcea.flexypool.strategy.IncrementPoolOnTimeoutConnectionAcquiringStrategy.Factory">
				<constructor-arg value="5"/>
			</bean>
			<bean class="com.vladmihalcea.flexypool.strategy.RetryConnectionAcquiringStrategy.Factory">
				<constructor-arg value="2"/>
			</bean>
		</array>
	</constructor-arg>
</bean>
----