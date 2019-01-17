`ENTRYPOINT [ "java",  "-noverify","-XX:TieredStopAtLevel=1","-XX:+UnlockExperimentalVMOptions", "-XX:+UseCGroupMemoryLimitForHeap", "-jar", "dataConsumer-1.0.0.jar" ]`
