Welcome to the ILog wiki!
基于现有的日志打印框架，我们封装了一套公有的日志打印方案，要求所有获取日志Logger的地方，统一采用新的方案
使用样例如下
private static final ILog   StaticLog = LogFactory.getLog(LogRequestFilter.class);
现有日志打印方案代码在taxi-log的公共组件中，使用时请引入taxi-log的最新版本的依赖

应用依赖的Log4j中做如下配置
<appender name="errorLogger" class="org.apache.log4j.DailyRollingFileAppender">
<param name="Encoding" value="UTF-8" />
<param name="File" value="${log.dir}/error.log" />
<param name="Append" value="true" />
<param name="DatePattern" value="'.'yyyy-MM-dd" />
<layout class="org.apache.log4j.PatternLayout">
<param name="ConversionPattern" value="%d{yyyy-MM-dd HH:mm:ss},%m%n" />
</layout>
</appender>
<logger name="errorLogger" additivity="false">
<level value="ERROR" />
<appender-ref ref="errorLogger" />
</logger>