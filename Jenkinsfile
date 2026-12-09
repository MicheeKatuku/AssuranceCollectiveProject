// Pipeline Jenkins déclaratif : même structure que .github/workflows/e2e.yml et azure-pipelines.yml (voir docs/ci-cd.md).
// Plugins requis : Pipeline, Docker Pipeline, JUnit, HTML Publisher.
//
// La qualité statique s'exécute à chaque build ; la CAMPAGNE contre le portail seulement quand un humain lance
// le build (« Build with Parameters ») : portail réel, compte réel, jamais de déclenchement automatique ni planifié.
//
// Identifiants facultatifs (Credentials > Secret text) : « ac-username », « ac-password », « ac-contract-id ».

def PLAYWRIGHT_IMAGE = 'mcr.microsoft.com/playwright:v1.65.2-noble' // DOIT suivre @playwright/test
// La campagne utilise cette image + Microsoft Edge (ci/playwright-edge.Dockerfile, construite une fois puis en cache) :
// les conteneurs Jenkins tournent sans droits root et ne peuvent pas installer Edge à la volée.

pipeline {
  agent none

  options {
    timeout(time: 45, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '30'))
    disableConcurrentBuilds()
    timestamps()
  }

  parameters {
    string(name: 'BROWSERS', defaultValue: 'edge', description: 'Navigateurs : edge, chromium, firefox, safari (séparés par des virgules ; Edge est prioritaire)')
    choice(name: 'AC_ENVIRONMENT', choices: ['production', 'recette'], description: 'Les cas @recette-uniquement ne s’exécutent qu’en recette')
    string(name: 'GREP', defaultValue: '', description: 'Filtre optionnel : @smoke, @connexion, TC-AC-CNX-005…')
  }

  environment {
    CI = 'true'
    BROWSERS = "${params.BROWSERS}"
    AC_ENVIRONMENT = "${params.AC_ENVIRONMENT}"
    GREP = "${params.GREP}"
    // Données personnelles à l'écran : capture seulement à l'étape qui échoue, ni trace ni vidéo.
    STEP_SCREENSHOTS = 'failure'
  }

  stages {
    stage('Qualité') {
      agent { docker { image PLAYWRIGHT_IMAGE; args '--ipc=host' } }
      environment {
        // L'utilisateur Jenkins du conteneur n'a pas de HOME inscriptible : cache npm dans l'espace de travail.
        HOME = "${env.WORKSPACE}"
        npm_config_cache = "${env.WORKSPACE}/.npm"
      }
      steps {
        sh 'npm ci --no-audit'
        sh 'npm run ci:verify'
        sh 'npm audit --audit-level=high'
        sh 'npm run test:list'
      }
    }

    stage('Campagne') {
      // Uniquement sur lancement manuel par un utilisateur.
      when { triggeredBy 'UserIdCause' }
      agent { dockerfile { filename 'ci/playwright-edge.Dockerfile'; args '--ipc=host' } }
      environment {
        HOME = "${env.WORKSPACE}"
        npm_config_cache = "${env.WORKSPACE}/.npm"
      }
      steps {
        sh 'npm ci --no-audit'
        sh 'npm run build'
        // Un test rouge rend le build « UNSTABLE » sans empêcher le rapport.
        catchError(buildResult: 'UNSTABLE', stageResult: 'UNSTABLE') {
          // Décommenter une fois les identifiants créés dans Jenkins :
          // withCredentials([
          //   string(credentialsId: 'ac-username', variable: 'AC_USERNAME'),
          //   string(credentialsId: 'ac-password', variable: 'AC_PASSWORD'),
          //   string(credentialsId: 'ac-contract-id', variable: 'AC_CONTRACT_ID'),
          // ]) {
          dir('projects/assurance-collective') {
            sh 'npx playwright test ${GREP:+--grep "$GREP"}'
          }
          // }
        }
        dir('projects/assurance-collective') {
          sh 'npm run report'
          sh 'npx allure quality-gate ./allure-results --max-failures 0'
        }
      }
      post {
        always {
          junit allowEmptyResults: true, testResults: 'projects/assurance-collective/reports/junit/*.xml'
          // Le rapport peut contenir des captures de l'espace membre : il reste dans Jenkins, accès restreint.
          publishHTML(target: [
            reportName: 'Rapport Allure',
            reportDir: 'projects/assurance-collective/allure-report',
            reportFiles: 'index.html',
            keepAll: true,
            alwaysLinkToLastBuild: true,
            allowMissing: true,
          ])
        }
      }
    }
  }
}
