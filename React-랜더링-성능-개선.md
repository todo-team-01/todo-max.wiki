# 카드 이동 기능 트러블슈팅
- Drag and Drop를 브라우저 API없이 mousemove, mousedown 등의 이벤트만 활용하여 직접 구현
- 랜더링 성능 이슈
- 마우스 이동시 Clone Card를 놓치는 문제

## 1. 왜 카드 이동시 버벅이며 부드럽지 못한가?
### `리액트에서 부모 컴포넌트가 재랜더링 될 경우 자식 컴포넌트가 props가 변경되지 않아도 재랜더링된다.`
- 위 사실을 이번 기회에 알게 되었는데, 저는 자식 컴포넌트가 props가 변경되지 않으면 재랜더링이 안된다고 알고 있었습니다.
- 가상돔이 랜더링시 똑같은 부분은 재랜더링을 안 한다는 생각하고 있었습니다.

## Main 컴포넌트 안에 수 많은 Card 컴포넌트 들이 재랜더링 중이였다.
```ts
let columnData: Column[] = [
  {
    columnId: 1,
    columnName: "해야 할 일",
    cards: CARDS,
  },
  /// ...
]
```
mock data의 일부입니다. 지금 data의 CARDS는 100개의 카드 정보를 가지고 있고 아래 생략되었지만 몇 개의 칼럼과 카드들이 더 있습니다.<br>
마우스를 움직일 때마다 화면에 100개가 넘는 card 컴포넌트를 모두 다시 렌더링하고 있었기 때문에 카드 이동이 버벅일 수 밖에 없었습니다.

```ts
{cards.map((cardData, index) => (
  <React.Fragment key={`${index}_${cardData.cardId}`}>
    {isCloneValid && cloneState.cardIndex === index && GhostCard}
    <Card
      key={`${index}_${cardData.cardId}`}
      cardData={cardData}
      onCardChanged={onCardChanged}
      setCloneCard={setCloneCard}
    />
  </React.Fragment>
))}
```
위 map이 마우스가 1px라도 움직일 때 마다 계속 랜더링 됐습니다.

## 어떻게 해결 했는가?

### React.memo 사용
- 원인이 Card 컴포넌트가 props가 변경되지 않았지만 부모 컴포넌트가 재랜더링 되었다는 이유로 랜더링되고 있기 때문에 memo를 이용해 props가 변경된 경우에만 랜더링되게 했습니다.

### useCallback 사용
- 부모로 부터 전달 받고 있는 함수는 부모가 랜더링될 때 마다 재생성되어 항상 다른 함수를 받게 됩니다.
- 그럼 React.memo를 사용해 도 항상 다른 함수가 오기 때문에 랜더링이 일어나 이를 방지하기 위해 useCallback을 추가 했습니다.

***

## 2. 왜 마우스 이동시 마우스가 Clone Card를 놓치는가?
```ts
const moveCard = useCallback(
  (e: React.MouseEvent) => {
    setPosition({ x: e.clientX, y: e.clientY });
  },
  [setPosition]

  // ...
  <div css={[cardStyle, cloneCardStyle]} onMouseMove={handleMouseMove}>
    // ...
  </div>
);
```
해당 함수를 `CloneCard` 컴포넌트 내에 위 함수를 onMouseMove를 했습니다.<br>
이 과정에서 mouseMove Event가 적용되는 속도 보다 빠르게 마우스를 움직이게 되면 마우스가 CloneCard 영역을 벗어나게 되어 더 이상 Event가 적용 안되는 문제였습니다.

## 어떻게 해결 했는가?
```ts
useEffect(() => {
  window.addEventListener("mousemove", moveCard);

  return () => {
    window.removeEventListener("mousemove", moveCard);
  };
}, [moveCard]);
```
CloneCard에 event를 적용하며 해결하고 싶었지만 해결하지 못했습니다. <br>
그래서 마우스가 영역을 벗어날수없는 전역에 mousemMove 이벤트를 걸었습니다.


## 개선 전/후
<details>
  <summary>개선 전 동영상</summary>

https://github.com/todo-team-01/todo-max/assets/41321198/67851a25-05f2-4cc3-a531-6a90e8af895e

</details>

<details>
  <summary>개선 후 동영상</summary>

https://github.com/todo-team-01/todo-max/assets/41321198/aacbc973-df32-4828-a503-57e4fe48b281

</details>

## 해당 PR : [링크](https://github.com/todo-team-01/todo-max/pull/74)
- https://github.com/todo-team-01/todo-max/pull/74