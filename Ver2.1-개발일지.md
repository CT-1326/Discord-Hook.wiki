프로젝트 개요
===
fly.io측도 여러 이슈로 무료화보단 종량제의 요금 플랜을 도입한다고 메일이 왔다.

따라서 신규 서비스 혹은 기존 서비스 변경 배포시 신용카드를 요구하기에 기왕 이리된거 종량제 요금의 Organization을 따로 만들어 해당 조직의 app으로 변경구축 하기로 결정했다.

- - -
프로젝트 구조
===
![207510625-38d421cd-8e6a-42f8-88fe-78ae593f4e51 drawio](https://github.com/CT-1326/Discord-Hook/assets/33346331/dc018fbc-ff17-415c-9682-e1fee991062c)

* [기존의 Upstash redis 엑세스를 통한 I/O 작업 대신 fly.io 자체 redis 연결 작업으로 최적의 지연시간 목적의 변경구축](https://fly.io/docs/reference/redis/)

* 기존의 레거시 코드를 간단 리팩토링
- - -
개발 내용
===
종량제 요금 플랜의 APP 생성
---
![image](https://github.com/CT-1326/Discord-Hook/assets/33346331/8045e718-1a7b-4377-8973-3ebdd11e5dfb)

이번에 나온 종량제 요금 플랜 *pay as you go* 의 Organization을 생성하고 해당 조직 app으로 만들기 위해 `fly deploy` 명령어를 입력

디렉토리에 배포파일 *fly.toml* 이 존재 시 해당 파일 내용 그대로 app 설정이 가능하나 이번에는 종량제 요금의 app으로 변경구축하는만큼 해당 설정으로 내용을 작성하고 redis를 연동

![image](https://github.com/CT-1326/Discord-Hook/assets/33346331/c540001e-c2b2-4e68-94b6-c541f8c88ea4)

![image](https://github.com/CT-1326/Discord-Hook/assets/33346331/834f01c7-8b2e-4a26-b75f-012f253caa4e)

> app과 해당 app의 redis 구축 완료


환경변수 작업 및 스케줄러 작성
---
```
const schedule = require('node-schedule');
require('dotenv').config();

schedule.scheduleJob('0 11 * * *', function () {
    drug();
});
schedule.scheduleJob('*/10 * * * *', function () {
    hotDeal();
});
```
fly.io 앱 자체 기능으로 secrets 메뉴가 존재해 해당 메뉴를 통해 환경변수 값들을 등록할 수 있지만 

코드 상으론 *.env* 파일을 만들어 관리해야 하기에 dotenv 와 cron 단위별 스케줄링 작업을 *index.js* 파일에 적용

Redis 연동
---
```
const redis = require('redis');
const client = redis.createClient({
    url: process.env.REDIS_URL || 'redis://localhost:6379'
});
```
Ver2.0에선 ioredis를 활용해 *upstash* 외부 플랫폼의 redis에 접근하였지만 

이번 Ver2.1은 app 생성부터 redis를 연동하였고 본 프로젝트가 ioredis를 사용할만큼의 기능을 소화하고 있는건 아니라 좀 더 기본을 다지고자 node-redis로 변경 및 적용

코드 리팩토링
---
### 메시지 전송 로그 처리
```
    try {
        ...
        await hook.send(embed);
        console.log('Successfully send!');
    } catch (error) {
        console.error('From : ', error);
    }
```
try/catch문을 작성해 전송 성공과 실패를 로그로 기록

### 핫딜 알림 최적화
```
            const crawlingResult = {};
            const postLength = $().length;
            for (let index = 1; index <= postLength; index++) {
                let postClassName = $()
                    .attr()
                    .class;
                if (postClassName === '...') {
                    let postID = $()
                        .text()
                        .replace(/\s/g, '');
                    let postTitle = $().text();
                    crawlingResult[postID] = postTitle;
                }
            }
```
우선 스크래핑 이후 해당 결과를 `id-title` 형식으로 객체 처리
```
            await client
                .on('error', err => console.error('Redis Client Error', err))
                .connect();
            const hotDealData = await client.sMembers('hotDealData');
            if (hotDealData.length != 0) {
                ...
            } else {
                ...
            }
            await client.disconnect();
```
이후 redis에 해당 핫딜 게시물 id 데이터가 저장되어 있는지 확인하는데

```
                await client.sAdd('hotDealData', Object.keys(crawlingResult));
                console.log('Successfully hotDealData Setup!');
```
비어 있을 경우 스크래핑 결과 객체를 set 형식으로 저장
```
                const FilterNewData = Object
                    .keys(crawlingResult)
                    .filter(item => !hotDealData.includes(item));
```
그렇지 않은 경우 기존의 redis에 적재된 값과 대조해 현재 redis에 없는 id 값을 신규 게시물로 판별
```
                if (FilterNewData.length != 0) {
                    const newData = FilterNewData.reduce((acc, key) => {
                        acc[key] = crawlingResult[key]
                        return acc;
                    }, {});
                    for (const key in newData) {
                        const embed = new MessageBuilder()
                            .setTitle(newData[key])
                            .setAuthor(
                                "HotDeal",
                                'https://img.ruliweb.com/img/2016/icon/ruliweb_icon_144_144.png'
                            )
                            .setURL('https://bbs.ruliweb.com/market/board/1020/read/' + key)
                            .setColor('#181696')
                            .setTimestamp();
                        await hook.send(embed);
                    }
                    await client.del('hotDealData');
                    await client.sAdd('hotDealData', Object.keys(crawlingResult));
                    console.log('Successfully hotDealData Update!');
                }
```
그렇게 판별된 신규 게시물을 디스코드 메시지로 작성해 전송

전송 이후에는 redis에 기존 핫딜 데이터를 지우고 현재 스크래핑 결과 객체를 set 형식으로 새로 저장

git push 시 fly.io 배포 자동화
---
```
      - name: Set up Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'

      - name: Install dependencies
        run: npm install

      - name: Install Flyctl
        run: |
          curl -L https://fly.io/install.sh | sh

      - name: Deploy to Fly.io
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
        run: |
          ~/.fly/bin/flyctl auth token $FLY_API_TOKEN
          ~/.fly/bin/flyctl deploy --config fly.toml
```
main 브랜치에 commit이 발생할 때 마다 해당 fly.io 앱으로 자동 배포 되게 끔 `github actions` 작성을 통한 CI/CD 구축
- - -
TMI
===
[fly.io 플랫폼을 통해 서버 앱을 만들면 기본적으로 인스턴스를 2개 생성한다고 한다. ~~안정성과 가용성을 위한다카드라~~](https://fly.io/docs/apps/scale-count/)

따라서 머신이 2개 기본 생성되어 모듈이 2번 호출되어 푸쉬 알람이 2번 오는 경우가 간혹 있어서 이를 위해 머신을 하나로만 제한해 알람이 한번만 오게 끔 설정해주었다.