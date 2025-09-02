
FROM amazon/aws-emr-spark:emr-6.14.0
WORKDIR /app
COPY student-filter-app.jar /app/student-filter-app.jar
ENTRYPOINT ["spark-submit", "--class", "StudentFilterApp", "/app/student-filter-app.jar"]
