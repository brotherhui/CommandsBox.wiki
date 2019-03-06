<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    
    <!-- <include resource="org/springframework/boot/logging/logback/defaults.xml" /> -->
    <include resource="org/springframework/boot/logging/logback/base.xml" />

<!--     <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder" />
    </appender> -->
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <layout class="ch.qos.logback.classic.PatternLayout">
            <Pattern>
                %d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n
            </Pattern>
        </layout>
    </appender>
    <root level="ERROR">
        <appender-ref ref="CONSOLE" />
    </root>
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>
</configuration>