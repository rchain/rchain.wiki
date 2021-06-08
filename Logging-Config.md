Logs are the most daily life for a node operators. Configuring the logs should be easy for node operators. RNODE is actually using [logback](http://logback.qos.ch) for log configuration.

The default log configuration is like below(You can find it in [here](https://github.com/rchain/rchain/blob/59557e632d506c2df5c6610fde4c8cc10f012296/node/src/main/resources/logback.xml)):
```xml
<configuration>

  <contextListener class="ch.qos.logback.classic.jul.LevelChangePropagator">
    <resetJUL>true</resetJUL>
  </contextListener>

  <statusListener class="ch.qos.logback.core.status.NopStatusListener" />

  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <filter class="ch.qos.logback.classic.filter.ThresholdFilter">
      <level>INFO</level>
    </filter>
    <!-- encoders are  by default assigned the type ch.qos.logback.classic.encoder.PatternLayoutEncoder -->
    <encoder>
      <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
    </encoder>
  </appender>

  <appender name="FILE" class="ch.qos.logback.core.FileAppender">
    <file>${rnode.data.dir}/rnode.log</file>
    <append>false</append>
    <encoder>
      <pattern>%d{ISO8601, UTC} [%thread] %-5level %logger - %msg%n</pattern>
    </encoder>
  </appender>

  <logger name="coop.rchain.shared.EventLogger" level="OFF" />
  <logger name="coop.rchain.rspace" level="info" />
  <logger name="org.http4s" level="warn" />
  <logger name="io.netty" level="warn" />
  <logger name="io.grpc" level="warn" />
  <logger name="org.http4s.blaze.channel.nio1.NIO1SocketServerGroup" level="OFF" />

  <root level="debug">
    <appender-ref ref="STDOUT" />
    <appender-ref ref="FILE" />
  </root>

</configuration>
```

If you want to run the RNODE with your own logging configurations, you can try the command line below
```sh
rnode -Dlogback.configurationFile=/path/to/your/own/logback.xml run your-arguments
```

## Logging configuration templates
Maybe most of the operators don't familiar with the (jvm) logging system and don't know how to config the configurations. Here are some configuration template for you to choose.

1. [TimeBasedRolling](https://github.com/rchain/rchain/blob/59557e632d506c2df5c6610fde4c8cc10f012296/node/src/main/resources/logging-template/logback-timeRolling.xml)
2. [SizeBasedRolling](https://github.com/rchain/rchain/blob/59557e632d506c2df5c6610fde4c8cc10f012296/node/src/main/resources/logging-template/logback-sizeRolling.xml)
3. [TimeAndSizeBasedRolling](https://github.com/rchain/rchain/blob/59557e632d506c2df5c6610fde4c8cc10f012296/node/src/main/resources/logging-template/logback-sizeTimeRolling.xml)