pipeline {
    agent any
    stages {
        stage('git repo & clean') {
            steps {
                bat '''
                if exist TicketBookingServiceJunitTesting (
                    rmdir /s /q TicketBookingServiceJunitTesting
                )
                '''
                bat "git clone https://github.com/kishancs2020/TicketBookingServiceJunitTesting.git"
                bat "mvn clean -f TicketBookingServiceJunitTesting/pom.xml"
            }
        }
        stage('install') {
            steps {
                bat "mvn install -f TicketBookingServiceJunitTesting/pom.xml"
            }
        }
        stage('test') {
            steps {
                bat "mvn test -f TicketBookingServiceJunitTesting/pom.xml"
            }
        }
        stage('package') {
            steps {
                bat "mvn package -f TicketBookingServiceJunitTesting/pom.xml"
            }
        }
    }
}
