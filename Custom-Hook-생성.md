커스텀 훅을 만들어서 로직의 재사용성을 올리고 중복코드를 줄이고자 했습니다.

# 1. useFetch
- 목적: 컴포넌트 렌더링 로직에서 반복적으로 데이터 요청/응답을 처리하는 로직을 분리하기 위해 hook을 만들었습니다.

```ts
import { useCallback, useEffect, useState } from "react";
import { http } from "utils/http";

interface UseFetchProps {
  url: string;
  method: "get" | "post" | "delete" | "put" | "patch";
  autoFetch?: boolean;
}

export const useFetch = ({
  url,
  method,
  autoFetch = false,
}: UseFetchProps): {
  response: any;
  errorMsg: string;
  loading: boolean;
  fetch: (body?: object) => Promise<void>;
} => {
  const [response, setResponse] = useState(null);
  const [errorMsg, setErrorMsg] = useState("");
  const [loading, setLoading] = useState(false);

  const fetch = useCallback(
    async (body?: object) => {
      setLoading(true);
      try {
        const res = await http[method](url, body);
        setResponse(res);
      } catch (error) {
        if (error instanceof Error) {
          console.error("HTTP Error: ", error.message);
          setErrorMsg(error.message);
        }
      } finally {
        setLoading(false);
      }
    },
    [url, method]
  );

  useEffect(() => {
    if (autoFetch) {
      fetch();
    }
  }, [url, method, autoFetch]);

  return { response, errorMsg, loading, fetch };
};

```

## http request util funcs
```ts
const defaultHeaders = {
  "Content-Type": "application/json",
};

const handleFetch = async (url: string, options?: RequestInit) => {
  const response = await fetch(url, options);

  if (!response.ok) {
    throw new Error(response.statusText);
  }

  return response && response.json();
};

export const http = {
  get: async (url: string) => handleFetch(url),

  post: async (url: string, body?: object) => {
    const options: RequestInit = {
      method: "POST",
      headers: defaultHeaders,
      body: JSON.stringify(body),
    };

    return handleFetch(url, options);
  },

  put: async (url: string, body?: object) => {
    const options: RequestInit = {
      method: "PUT",
      headers: defaultHeaders,
      body: JSON.stringify(body),
    };

    return handleFetch(url, options);
  },

  delete: async (url: string) => {
    const options: RequestInit = {
      method: "DELETE",
    };

    return handleFetch(url, options);
  },

  patch: async (url: string, body?: object) => {
    const options = {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify(body),
    };

    return handleFetch(url, options);
  },
};

```

## 사용 예시
- 새로운 카드 추가, 카드 수정

```ts
  const [title, setTitle] = useState(cardData?.cardTitle || "");
  const [content, setContent] = useState(cardData?.cardContent || "");

  const { fetch: fetchAdd } = useFetch({
    url: "/api/cards",
    method: "post",
  });

  const { fetch: fetchUpdate } = useFetch({
    url: `/api/cards/${cardData?.cardId}`,
    method: "put",
  });

  const handleClickSubmit = async () => {
    const fetchType = {
      add: () =>
        fetchAdd({
          columnId: columnId,
          cardTitle: title,
          cardContent: content,
        }),
      edit: () =>
        fetchUpdate({
          changedCardTitle: title,
          changedCardContent: content,
        }),
    };

    await fetchType[type]();
    onSubmit();
  };
```

# 2. useOutsideClick
- Params: ref, callback
- 원하는 요소의 Ref와 해당 요소 외부 위치를 클릭했을 때 실행할 callback을 인자로 받습니다.

### listener 함수를 mousedown event handler로 document에 등록
- 현재 ref.current가 없거나 해당 요소를 포함한 위치인 경우는 Early Return
- 그렇지 않은 경우 callback 실행

```ts
import { useEffect } from "react";

interface UseOutsideClickProps {
  ref: React.RefObject<HTMLElement>;
  callback: () => void;
}

export const useOutsideClick = ({ ref, callback }: UseOutsideClickProps) => {
  useEffect(() => {
    const listener = (e: MouseEvent) => {
      const targetNode = e.target as Node;

      if (!ref.current || ref.current.contains(targetNode)) {
        return;
      }

      callback();
    };

    document.addEventListener("mousedown", listener);

    return () => {
      document.removeEventListener("mousedown", listener);
    };
  }, [ref, callback]);
};
```

## 사용 예시
- 칼럼 제목 수정 텍스트 필드 외의 다른 곳을 클릭할 때 onUpdateName을 실행하여 수정 사항을 반영합니다.

```ts
  const inputRef = useRef<HTMLInputElement>(null);

  const onUpdateName = async () => {
    onNameOutsideClick();

    if (columnName !== updatedName) {
      await updateColumnFetch({ changedColumnName: updatedName });
      onMainChanged();
    }
  };

  useOutsideClick({
    ref: inputRef,
    callback: onUpdateName,
  });
```