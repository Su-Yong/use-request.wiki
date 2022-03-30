# use-request
의존성 없는 React를 위한 Data Fetch 라이브러리

# 특징
* 의존성 없음
* 작은 번들 사이즈 (~25KB)
* 불필요한 리렌더링 방지
* React-Native 지원
* TypeScript 지원

# 설치
`npm install use-request`

혹은

`yarn add use-request`

# 사용법
```tsx
interface Post {
  title: string;
  content: string;
  author: string;
}

const fetcher = async (url, body: Post): Promise<Post> => (await fetch(url, {
  method: 'POST',
  body: JSON.stringify(body),
  headers: {
    'Content-Type': 'application/json',
  },
})).json();

const Component = () => {
  const { data, fetcher } = useRequest('https://example.com/upload', { fetcher });

  const onClick = () => {
    fetcher({
      title: 'title',
      content: 'content',
      author: 'author',
    });
  }

  return (
    <div>
      {data && <div>upload success</div>}
      <button onClick={onClick}>Upload</button>
    </div>
  );
};
```

# [문서](https://github.com/Su-Yong/use-request/wiki)
* [English](https://github.com/Su-Yong/use-request/wiki/Home)
* [한국어](https://github.com/Su-Yong/use-request/wiki/Home(ko))

# [기여자](https://github.com/Su-Yong/use-request/contributors)
|[Su-Yong](https://github.com/Su-Yong)|
|---|
|<img width="100px" height="100px" src="https://github.com/Su-Yong.png"/>|
