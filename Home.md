# use-request
Zero dependency data fetch library for React

# Features
* Zero dependency
* light bundle size (~25KB)
* Prevent useless rerender
* Support React-Native
* Support TypeScript

# Installation
`npm install use-request`

or

`yarn add use-request`

# Usage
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

# [Document](https://github.com/Su-Yong/use-request/wiki)
* [English](https://github.com/Su-Yong/use-request/wiki/Home)
* [한국어](https://github.com/Su-Yong/use-request/wiki/Home(ko))

# [Contributors](https://github.com/Su-Yong/use-request/contributors)
|[Su-Yong](https://github.com/Su-Yong)|
|---|
|<img width="100px" height="100px" src="https://github.com/Su-Yong.png"/>|
