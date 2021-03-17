This app uses Basic Access Authentication. More info at https://en.wikipedia.org/wiki/Basic_access_authentication

### Swagger UI

**URL:** https://cspinetta-minesweeper-api.herokuapp.com/docs/swagger-ui/index.html?url=/assets/swagger.json

[[/images/swagger-api-doc_v3.png|Swagger UI]]

### curl's examples

* **/health-check**

```shell script
curl -X GET https://cspinetta-minesweeper-api.herokuapp.com/health-check
```

* **/players**

**Create:**

```shell script
curl --request POST \
  --url https://cspinetta-minesweeper-api.herokuapp.com/player \
  --header 'Content-Type: application/json' \
  --data '{
	"username": "<username>",
	"password": "<password>"
}'
```

**Get by ID:**

```shell script
curl --request GET \
  --url https://cspinetta-minesweeper-api.herokuapp.com/player \
  --header 'Authorization: Basic <credentials>'
```

**Delete by ID:**

```shell script
curl --request DELETE \
  --url https://cspinetta-minesweeper-api.herokuapp.com/player/2 \
  --header 'Authorization: Basic <credentials>'
```

* **/games**

**Create a new one:**

```shell script
curl --request POST \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <credentials>' \
  --data '{
	"playerId": 1,
	"height": 10,
	"width": 10,
	"mines": 4
}'
```

**Get by ID:**

```shell script
curl --request GET \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games/1 \
  --header 'Authorization: Basic <credentials>'
```

**Reveal a cell:**

```shell script
curl --request PATCH \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games/1 \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <credentials>' \ 
  --data '{
	"action": "reveal",
	"position": {
		"x": 8,
		"y": 10
	}
}'
```

**Set a question flag:**

```shell script
curl --request PATCH \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games/1 \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <credentials>' \ 
  --data '{
	"action": "set-question-flag",
	"position": {
		"x": 8,
		"y": 10
	}
}'
```

**Set a red flag:**

```shell script
curl --request PATCH \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games/1 \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <credentials>' \ 
  --data '{
	"action": "set-red-flag",
	"position": {
		"x": 8,
		"y": 10
	}
}'
```

**Clean a cell:**

```shell script
curl --request PATCH \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games/1 \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <credentials>' \ 
  --data '{
	"action": "clean",
	"position": {
		"x": 8,
		"y": 10
	}
}'
```

**Pause / Resume:**

```shell script
curl --request POST \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games/1/state \
  --header 'Content-Type: application/json' \
  --header 'Authorization: Basic <credentials>' \ 
  --data '{
  "action": "pause"
}'
```

Actions: `pause` and `resume`.

**Print board in ASCII:**

```shell script
curl --request GET \
  --url https://cspinetta-minesweeper-api.herokuapp.com/games/1/ascii \
  --header 'Authorization: Basic <credentials>'
```

Optional param `debug=true` to show the mines.
