pipeline{
    agent any
    stages{
        steps('Build'){
            stage{
                echo 'Building HTML Project'
            }
        }
        stage{
            steps('View html project'){
                bat 'type index.html'
            }
        }
}
}