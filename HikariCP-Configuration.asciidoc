== http://brettwooldridge.github.io/HikariCP/[HikariCP]

=== Maven dependency

[source,xml]
----
<dependency>
	<groupId>com.vladmihalcea</groupId>
	<artifactId>flexy-hikaricp</artifactId>
	<version>${flexy-pool.version}</version>
</dependency>
----

=== Data Source Specific Configuration

[source,xml]
----
<bean id="poolingDataSource" class="com.zaxxer.hikari.HikariDataSource" destroy-method="close">
	<property name="dataSourceClassName" value="${jdbc.dataSourceClassName}" />
	<property name="dataSourceProperties">
		<props>
			<prop key="url">${jdbc.url}</prop>
			<prop key="user">${jdbc.username}</prop>
			<prop key="password">${jdbc.password}</prop>
		</props>
	</property>
	<property name="minimumPoolSize" value="1"/>
	<property name="maximumPoolSize" value="3"/>
	<property name="connectionTimeout" value="1000"/>
</bean>
----
==== Spring Java-Bean Configuration

[source,java]
----
@org.springframework.context.annotation.Configuration
public class FlexyPoolConfiguration {

    @Autowired
    private HikariDataSource poolingDataSource;

    @Value("${flexy.pool.uniqueId}")
    private String uniqueId;

    @Bean
    public Configuration<HikariDataSource> configuration() {
        return new Configuration.Builder<HikariDataSource>(
                uniqueId,
                poolingDataSource,
                CodahaleMetrics.FACTORY,
                HikariCPPoolAdapter.FACTORY
        ).build();
    }

    @Bean(initMethod = "start", destroyMethod = "stop")
    public FlexyPoolDataSource dataSource() {
        Configuration<HikariDataSource> configuration = configuration();
        return new FlexyPoolDataSource<HikariDataSource>(configuration,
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
	<constructor-arg value="#{ T(com.vladmihalcea.flexypool.adaptor.HikariCPPoolAdapter).FACTORY }"/>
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