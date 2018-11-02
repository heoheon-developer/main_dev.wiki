1. 설정 파일 추가

 resources 폴더에 log4jdbc.log4j2.properties 파일 추가

log4jdbc.spylogdelegator.name=net.sf.log4jdbc.log.slf4j.Slf4jSpyLogDelegator


2. log4j 설정

 spring boot 는 application.properties 에서 log4j 설정

logging.level.*=DEBUG



