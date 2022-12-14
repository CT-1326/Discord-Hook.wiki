프로젝트 개요
===
[Heroku가 유료화 서비스로 전환됨으로써](https://blog.heroku.com/eco-and-mini-plans-ga) 새로운 서버리스 플랫폼으로 마이그레이션이 필요해졌다.

따라서 이번 Ver2.0에선 이전한 플랫폼 마이그레이션 내용을 작성해본다.
- - -
프로젝트 구조
===
![제목 없는 다이어그램 drawio](https://user-images.githubusercontent.com/33346331/207510625-38d421cd-8e6a-42f8-88fe-78ae593f4e51.png)

* Heroku -> Fly.io로 이전
* Redis에는 Upstash redis로 변경
- - -
개발 내용
===
## Fly.io로 Node.js 배포
```
const express = require("express");
const app = express();
const port = process.env.PORT || 3000;

app.get([
    "/", "/:name"
], (req, res) => {
    greeting = "<h1>Hello From Node on Fly!</h1>";
    name = req.params["name"];
    if (name) {
        res.send(greeting + "</br>and hello to " + name);
    } else {
        res.send(greeting);
    }
});

app.listen(port, () => {});
```
express.js 기본 코드를 작성하고 `flyctl launch && deploy` 명령어를 통해 toml 파일 생성 및 배포 작업을 수행

## 스케줄러 작성
```
const drug = require('./scripts/drug');
const gongmo = require('./scripts/gongmo');
const hotDeal = require('./scripts/hotDeal');

app.listen(port, () => {
    schedule.scheduleJob('0 22 * * *', function () {
        drug();
    });
    schedule.scheduleJob('0 11 * * *', function () {
        drug();
    });

    schedule.scheduleJob('*/10 * * * *', function () {
        hotDeal();
    });

    schedule.scheduleJob('0 * * * *', function () {
        gongmo();
    });
});
```
`node-schedule`를 통해 cron 단위 스케줄러를 작성 및 관련 모듈을 호출

## Upstash redis 연동
```
const Redis = require("ioredis");
const client = new Redis(process.env.REDIS_URL);

module.exports = function () {}
```
`ioredis`를 통해 upstash에 생성한 redis를 연동

그 이후로 내용은 Ver1.0과 동일
- - -
TMI
===
막상 문서로 작성해보니 별 내용 없는것처럼 보이긴 한다.

근데 정작 한참 마이그레이션 진행할 땐 환경변수에 연동 충돌 등등 별에별 이슈를 봐가면서 하루종일 시간이 걸렸던거같다...

그래도 성공했으니 만족스럽고 fly.io랑 Upstash도 Heroku처럼 유료화를 선언 안했으면 하는 바램...