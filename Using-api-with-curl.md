Check if jmm (api interface) is running
`curl -i -H "Accept: application/json" http://127.0.0.1:8111/api/version`

Lets retrieve apikey for our user (or generate one if there is non) that was send to by api using POST
`curl -i -H "Content-Type: application/json" -X POST -d '{"user":"default","pass":"","device":"console"}' http://127.0.0.1:8111/api/auth`

Every call that need proper auth use apikey header. For example to retrieve information about episode of id=1
`curl -i -H "Accept: application/json" -H "apikey: 668a21b5-5145-4cbe-8cc2-d21889639c5e" http96:8111/api/ep/1`

668a21b5-5145-4cbe-8cc1-d21889639c5d