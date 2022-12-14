### 발표: 서효석

- React query + Recoil 사용기
    
    ## React query
    
    ```jsx
    import { useQuery } from "react-query";
    import axios from "axios";
    
    const fetchUsers = async () => {
      const { data } = await axios.get(
        `https://jsonplaceholder.typicode.com/users`
      );
      return data;
    };
    
    export default Component() => {
      const { status, data, error } = useQuery("users", fetchUsers);
      return (<div>페이지</div>);
    };
    ```
    
    한 컴포넌트 내에서 react query 를 쓰기 위해서는 다음과 같이 많은 코드가 필요해진다.
    
    어떻게 하면 효율적으로 관리할까?? 
    
    ⇒  관심사 분리를 해보자 
    
    ⇒ api 요청 / react-query분리
    
    ```jsx
    import axios from "axios";
    
    export const fetchUsers = async () => {
      const { data } = await axios.get(
        `https://jsonplaceholder.typicode.com/users`
      );
      return data;
    };
    ```
    
    ```jsx
    import {fetchUsers} from '..someWhere'
    import { useQuery } from "react-query";
    
    export default Component() => {
      const { status, data, error } = useQuery("users", fetchUsers);
      return (<div>페이지</div>);
    };
    ```
    
    api요청이 바뀐다 → 분리된 요청을 수정
    
    react query 옵션이 바뀐다 → 분리된 react-query를 수정
    
    ```jsx
    import {fetchUsers} from '..someWhere'
    import { useQuery } from "react-query";
    
    export default Component() => {
    	const { data, isLoading, error, isFetching } = useQuery(
        ["question", id],
        () => fetchUsers(id),
        { refetchOnWindowFocus: false, staleTime: 10000, refetchOnMount: false }
      );
    	return (<div></div>)
    };
    
    ```
    
    그래도 길다. 
    
    또 한 컴포넌트에서 쓰는것이 아니라 여러 컴포넌트에서 쓸 수 있다.
    
    ⇒ 모든 컴프넌트에 똑같은 코드를 써야 한다
    
    ⇒ 비효율적
    
    ```jsx
    import axios from "axios";
    
    export const fetchUsers = async () => {
      const { data } = await axios.get(
        `https://jsonplaceholder.typicode.com/users`
      );
      return data;
    };
    ```
    
    ```jsx
    import {fetchUsers} from '..someWhere'
    import { useQuery } from "react-query";
    
    export const useUserQuery = async () => {
    	const { data, isLoading, error, isFetching } = useQuery(
        ["question", id],
        () => fetchUsers(id),
        { refetchOnWindowFocus: false, staleTime: 10000, refetchOnMount: false }
      );
    	return {data, isLoading, erro, isFetching}
    }
    ```
    
    ```jsx
    import { useUserQuery} from '..someWhere'
    
    export default Component() => {
    	const { data, isLoading, error, isFetching } = useUserQuery()
    	return (<div></div>)
    };
    
    ```
    
    깔끔해졌다! 
    
    ## Recoil
    
    ```jsx
    import { atom } from "@tanstack/react-query";
    export const text= atom({
      key: 'textState', // unique ID (다른 atoms/selectors을 구별하기 위해서)
      default: '', // default value (aka initial value)
    });
    ```
    
    ```jsx
    ->import { text } from '..someWhere'
    ->import { useRecoilState } from "@tanstack/react-query";
    export default Component() => {
    	-> const [text, setText] = useRecoilState(text)
    	return (<div></div>)
    };
    
    ```
    
    기본 사용법이다. react-query와 비슷한 문제가 발생. 여러 컴포넌트에서 recoil이 사용될때
    
    화살표로 표시된 코드가 반복된다 
    
    ```jsx
    import { atom, useRecoilState } from "@tanstack/react-query";
    
    const text= atom({
      key: 'textState', // unique ID (다른 atoms/selectors을 구별하기 위해서)
      default: '', // default value (aka initial value)
    });
    
    const testState = () => {
    	return useRecoilState(text)
    }
    export {text, textState}
    ```
    
    ```jsx
    import { textState } from '..someWhere'
    export default Component() => {
    	const [text, setText] = textState(text)
    	return (<div></div>)
    };
    
    ```
    
    깔끔해졌다 ⇒ 한 컴포넌트에 리코일이 많을수록 더욱 효과가 좋다.
    
![image](https://user-images.githubusercontent.com/106823684/207484071-2c3fa606-6a12-43f0-a942-98fbc2590f06.png)
    
![image](https://user-images.githubusercontent.com/106823684/207483994-951ac3cb-4aaf-4dc2-b0b2-a5e756b3d89b.png)
    
    실제 리팩토링 결과
    
    ## Recoil + React Query 활용기
    
![image](https://user-images.githubusercontent.com/106823684/207483976-d4c40026-9db8-4568-85ce-cd6bf37d5171.png)
    
    메인 페이지에서 카테고리에 따라 포스트 필터링이 필요했다.
    
    ```jsx
    쿼리 키에 매칭되어 값이 기록된다.
    
    queryKey: ["posts", ...categoryArr],
    categoryArr => [1,2,3,4]
    
    예를들어 네트워크, 알고리즘, 운영체제, 웹공통을 순서대로 클릭한다고 하자
    [1] => [1,2]=>[1,2,3]=>[1,2,3,4]
    
    이후 네트워크를 없앴다가 다시 클릭한다
    [2,3,4] => [2,3,4,1] 
    
    태그가 선택된건 다르지만 순서가 달라져 다른 키로 인식한다
    
    selctor를 이용해 어레이를 sort 시킨다
    
    const categoryArray = atom<number[]>({
      key: "categoryArray",
      default: [],
    });
    
    const categoryArrayState = () => {
      return useRecoilState(categoryArray);
    };
    
    const categoryArraySorted = selector({
      key: "categoryArraySorted",
      get: ({ get }) => {
        const temp = get(categoryArray);
        const toSort = [...temp];
        toSort.sort();
        return toSort;
      },
    });
    
    const categoryArraySortedValue = () => {
      return useRecoilValue(categoryArraySorted);
    };
    
    ```
    
    [[https://streamls.tistory.com/entry/React-query-를-활용한-비동기-요청-예제](https://streamls.tistory.com/entry/React-query-%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%9A%94%EC%B2%AD-%EC%98%88%EC%A0%9C)](https://streamls.tistory.com/entry/React-query-%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%9C-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%9A%94%EC%B2%AD-%EC%98%88%EC%A0%9C)
    
    [[https://velog.io/@hwanieee/Recoil-시작하기](https://velog.io/@hwanieee/Recoil-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)](https://velog.io/@hwanieee/Recoil-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)
    

- 이슈 : mediasoup 적용기
    
![image](https://user-images.githubusercontent.com/106823684/207483932-9b8e859c-d3b3-482e-932e-ad0d84adc22b.png)
    
    화상채팅을 SFU로 구현하기 위해 필요한 라이브러리이다. 
    
    어찌어찌 잘 공부해서 데모 코드를 만들었다 
    
    로컬에서 잘 돌아가는 것을 확인 ⇒ 서버에 배포
    
![image](https://user-images.githubusercontent.com/106823684/207483898-539fd4a7-a130-4ca3-baf0-2ea9a6d88eac.png)
    
    에러가 발생했다…
    
    해결하기 위해 실행했던 방법
    
    1. mediasoup git 에 들어가서 issue, pull request를 전부 확인 해 보았다 
    
    ⇒ 나와 같은 문제가 발생한 사람이 없었다.
    
    1. 에러를 직접 핸들링 해보자 
    
    ⇒ 에러 사항을 직접 고쳐보자 (패기)
    
    ⇒ 에러 내용을 구글링 하니 SDP에 ‘/n’라인을 추가해주면 된다고 했다. 따라서 직접 node_modules안에 있는 mediasoup를 콘솔로 찍어봤다 
    
    ⇒ 수정이 되지 않았다. 슬랙에도 질문을 올렸는데 조은님이 디버깅 해보라고 하셨다 
    
![image](https://user-images.githubusercontent.com/106823684/207483881-8172c6e4-3358-43bf-a2c8-61a4961b29ad.png)
    
![image](https://user-images.githubusercontent.com/106823684/207483865-c16ee4d4-002a-49b2-8dd2-81cf85f77e99.png)
    
![image](https://user-images.githubusercontent.com/106823684/207483838-2a16b504-0cf9-49fc-a44b-87d3a85b639f.png)
    
![image](https://user-images.githubusercontent.com/106823684/207483808-e55843a4-1046-43d5-9757-58b238698952.png)
    
    디버깅은 성공했지만, 값이 잘못되어있지 않았다.
    
    이후 같이 데모 코드를 작성한 다른 캠퍼분이 서버에서 배포 성공
    
    ⇒ 새로 서버를 파서 배포를 옮겼다
    
    ⇒ 똑같은 에러가 발생했다…..
    
    ⇒ 알고보니 next.js버전 문제  , 안정화 버전이 7일 전에 나왔는데 나는 그전 버전을 받았었고, 다른 캠퍼분은 안정화 버전을 받았었다. 문제 해결 !!!