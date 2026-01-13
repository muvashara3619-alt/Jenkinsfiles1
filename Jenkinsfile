pipeline{
    // need to add agents
    agent any
    
    tools{
        // here mymaven is tool configured under global tool configuration
        // new tools added
        maven 'M2_HOME'
    }
    
    stages{
        
        stage('Clone repo')
        
        {
            steps{
                git 'https://github.com/github-simplilearn-net/MavenBuild.git'
            }
        }
        
        stage('Compile Code')
        {
            steps{
           
                bat 'mvn compile'
            }
        }
    
               stage('Test Code')
        {
         
            steps{
              
                bat 'mvn test'
            }
            post{
                success{
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
          stage('Package Code')
        {
            steps{
      
                bat 'mvn package'
            }
        }
    }
}
