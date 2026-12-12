pipeline {
    agent any
    environment {
        // Bezpieczne pobieranie sekretów z Jenkins Credential Store
        TOKEN = credentials('example-token')
    }
    stages {
        stage('Use Secret') {
            steps {
                // Bezpieczne użycie sekretu - wartość nie jest widoczna w logach
                echo "Używam tokenu, który zaczyna się od: ${TOKEN[0..3]}..."

                // Symulacja użycia tokenu w poleceniu, np. do autoryzacji z API
                script {
                    // W rzeczywistości użyłbyś tokenu w prawdziwym poleceniu
                    echo "Udana autoryzacja z tokenem!"
                }
            }
        }
        stage('Credential Binding') {
            steps {
                // Alternatywny sposób użycia credentials
                withCredentials([string(credentialsId: 'example-token', variable: 'API_TOKEN')]) {
                    echo "Używam API token, który zaczyna się od: ${API_TOKEN[0..3]}..."
                    // W rzeczywistości użyłbyś tokenu w prawdziwym poleceniu
                }
            }
        }
    }
}
