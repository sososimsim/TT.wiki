<img width="532" alt="2017-08-17 1 55 23" src="https://user-images.githubusercontent.com/18319896/29397741-5a161b3e-835b-11e7-8599-bbcddbd8f49c.png">

- 오늘의 Date를 예시와 같은 텍스트로 만들어서 보여준다.

```javascript
const DAY = ["월요일", "화요일", "수요일", "목요일", "금요일", "토요일", "일요일"];

class TodayInfo extends Component {

  _getMonthString(){
    return (new Date().getMonth() + 1) + "월";
  }

  _getDateString(){
    return new Date().getDate() + "일";
  }

  _getDayString(){
    const now = new Date();
    const dayIndex = now.getDay() - 1;
    return DAY[dayIndex];
  }

  render(){
    return(
      <section id="today-info">
        <h2 className="today-date">오늘은<br/>
        <b>{this._getMonthString()} {this._getDateString()}</b><br/>
        <b>{this._getDayString()}</b>입니다
        </h2>
      </section>
    );
  }
}
```
으으으으으음 어떻게 하면 더 깔끔하게 만들 수 있을 지 고민해보자.

>- 다국어 대응은 어찌할 수 있을까?
>- '오늘' 날짜에 대한 정보도 사실 컴포넌트들에서 계속 쓰이는데, 공통으로 빼야할까? 뺄 수 있나?