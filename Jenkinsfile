pipeline{
	agent any
	stages{
		stage('Checkout'){
			steps{
				echo "Getting source code from Github"
				sh 'pwd'
			}
		}
		stage('Build'){
			steps{
				echo "Building the application"
				sh 'whoami'
			}
		}
		stage('Test'){
			steps{
				echo "Testing the testcases"
				sh 'date'
			}
		}
		stage('Deploy'){
			steps{
				echo "Deploying to production server"
			}
		}
	}
	post{
		success{
			echo "deployment successfully completed"
		}
		failure{
			echo " deployment failed"
		}
    always{
      echo "pipeline execution completed"
    }
	}
}
