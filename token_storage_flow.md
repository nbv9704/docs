# Cách xử lý lưu token hiện tại trong Market Web

Tài liệu này mô tả cách frontend hiện tại đang lưu, đọc, refresh và xóa token trong dự án `Market_Web`.

## 1. Các file liên quan

```text
src/shared/utils/keycloak.ts
src/shared/utils/tokenManager.ts
src/shared/utils/refreshToken.ts
src/shared/utils/storage.ts
src/shared/utils/desEncryt.ts
src/configs/axios.ts
src/constants/storageKeys.ts
src/main.tsx
```

## 2. Token đang được lưu ở đâu?

Token hiện tại được lưu trong `localStorage`, thông qua `tokenManager`:

```ts
src/shared/utils/tokenManager.ts
```

Các key localStorage được định nghĩa tại:

```ts
src/constants/storageKeys.ts
```

```ts
export const LOCAL_STORAGE_KEYS = {
  accessToken: "hkuyewwbđb",
  refreshToken: "fyjghkertw43",
  idToken: "id_token_key",
  roles: "adzxcuoig",
  layout: "_layout",
  menu: "mahfdfe",
  language: "language",
};
```

Các key token được đặt tên dạng khó đoán hơn thay vì dùng tên trực tiếp như `access_token` hoặc `refresh_token`.

## 3. Wrapper đọc/ghi localStorage

Project dùng wrapper `lcStorage`:

```ts
src/shared/utils/storage.ts
```

```ts
export const lcStorage = {
  get: <T = any>(key: string): T | undefined => {
    return localStorage.getItem(key) !== 'undefined'
      ? JSON.parse(localStorage.getItem(key) as string)
      : undefined;
  },
  set: (key: string, value: any): void => {
    localStorage.setItem(key, JSON.stringify(value));
  },
  delete: (key: string) => {
    localStorage.removeItem(key);
  },
};
```

Vì vậy giá trị token khi lưu sẽ được `JSON.stringify` trước khi đưa vào `localStorage`.

## 4. Token có được mã hóa không?

Có, nhưng chỉ trong môi trường không phải development.

Trong `tokenManager.ts`, ví dụ với access token:

```ts
const setAccessToken = (token: string): void => {
  if (import.meta.env.NODE_ENV === "development") {
    accessToken = token;
  } else {
    accessToken = encryptDES(token);
  }

  lcStorage.set(LOCAL_STORAGE_KEYS.accessToken, accessToken);
};
```

Khi đọc token:

```ts
const getAccessToken = (): string | undefined => {
  if (!accessToken) return undefined;

  try {
    if (import.meta.env.NODE_ENV === "development") {
      return accessToken;
    } else {
      return decryptDES(accessToken);
    }
  } catch {
    return undefined;
  }
};
```

### Development

Ở môi trường development, token được lưu plain text.

Ví dụ:

```text
localStorage["hkuyewwbđb"] = "<access_token>"
```

### Production / non-development

Ở môi trường không phải development, token được mã hóa DES trước khi lưu.

Hàm mã hóa nằm ở:

```ts
src/shared/utils/desEncryt.ts
```

```ts
export function encryptDES(
  message: string,
  key: string = import.meta.env.VITE_DES_ENCRYPT_KEY as string
) {
  const base64Encoded = window.btoa(encodeURIComponent(message));
  const keyWords = CryptoJS.enc.Utf8.parse(key);
  const ivWords = CryptoJS.lib.WordArray.create([0, 0]);
  const encrypted = CryptoJS.DES.encrypt(base64Encoded, keyWords, { iv: ivWords });

  return encrypted.toString();
}
```

Key mã hóa lấy từ biến môi trường:

```text
VITE_DES_ENCRYPT_KEY
```

> [!IMPORTANT]
> DES ở frontend chỉ giúp tránh hiển thị token plain text trực tiếp trong localStorage. Đây không phải là cơ chế bảo mật tuyệt đối vì key mã hóa vẫn nằm trong frontend bundle/env.

## 5. Khi app khởi động thì token được dùng như thế nào?

Entry point của app nằm ở:

```ts
src/main.tsx
```

App gọi:

```ts
initKeycloak(() => {
  updateTokenInterval();
  root.render(...);
});
```

Trong `keycloak.ts`, hàm `initKeycloak` đọc token đã lưu:

```ts
const storedAccessToken = tokenManager.getAccessToken();
const storedRefreshToken = tokenManager.getRefreshToken();
```

Sau đó truyền token cũ vào Keycloak:

```ts
keycloak.init({
  onLoad: 'check-sso',
  pkceMethod: 'S256',
  checkLoginIframe: false,
  token: storedAccessToken,
  refreshToken: storedRefreshToken,
})
```

Ý nghĩa:

- Nếu localStorage còn token hợp lệ, app cố gắng reuse token đó.
- `onLoad: 'check-sso'` nghĩa là app kiểm tra phiên SSO hiện tại thay vì ép login ngay lập tức.
- Sau khi init xong, app mới render UI.

## 6. Khi Keycloak authenticated thành công

Nếu Keycloak xác thực thành công:

```ts
if (authenticated) {
  tokenManager.setAccessToken(keycloak.token || '');

  if (keycloak.refreshToken) {
    tokenManager.setRefreshToken(keycloak.refreshToken);
  }

  if (keycloak.idToken) {
    tokenManager.setIdToken(keycloak.idToken);
  }

  setupTokenRefresh(keycloak);
}
```

Các giá trị được lưu lại:

- `accessToken`
- `refreshToken`
- `idToken`
- `roles`

## 7. Role đang được lưu như thế nào?

Role cũng được lưu qua `tokenManager.setRoles`.

Trong `keycloak.ts` hiện có logic:

```ts
const realmRoles = keycloak.realmAccess?.roles || [];
const validAppRoles = ['admin', 'banQuanLy', 'phongKinhTe'];
const hasValidRole = realmRoles.some(role => validAppRoles.includes(role));

const fallbackRole = (import.meta.env.VITE_FALLBACK_ROLE || 'banQuanLy') as
  | 'admin'
  | 'banQuanLy'
  | 'phongKinhTe';

tokenManager.setRoles(hasValidRole ? realmRoles : [fallbackRole]);
```

Nếu token không có role hợp lệ trong danh sách:

```ts
['admin', 'banQuanLy', 'phongKinhTe']
```

thì app dùng fallback role.

> [!WARNING]
> Đây là logic tạm cho giai đoạn testing. Trước production cần bỏ fallback role và khôi phục kiểm soát RBAC đúng theo Keycloak.

## 8. Token được gắn vào API request như thế nào?

Axios config nằm ở:

```ts
src/configs/axios.ts
```

Request interceptor đọc access token:

```ts
const accessToken = tokenManager.getAccessToken();
```

Sau đó gắn vào header:

```ts
if (accessToken && config.headers) {
  config.headers['Authorization'] = 'Bearer ' + accessToken;
}
```

Vì vậy mọi request đi qua `axiosClient` sẽ tự động có header:

```http
Authorization: Bearer <access_token>
```

## 9. Các cơ chế refresh token hiện tại

Hiện tại project có nhiều cơ chế refresh token cùng tồn tại.

### 9.1. Refresh khi Keycloak báo token hết hạn

Trong `setupTokenRefresh`:

```ts
keycloak.onTokenExpired = () => {
  keycloak.refreshToken().then((refreshed: boolean) => {
    if (refreshed) {
      tokenManager.setAccessToken(keycloak.token || '');

      if (keycloak.refreshToken) {
        tokenManager.setRefreshToken(keycloak.refreshToken);
      }
    } else {
      tokenManager.removeAllToken();
      window.location.href = '/';
    }
  });
};
```

Khi token hết hạn, Keycloak cố refresh và lưu token mới.

### 9.2. Refresh trước khi token hết hạn 60 giây

Cũng trong `setupTokenRefresh`:

```ts
if (keycloak.tokenParsed?.exp) {
  const expiresIn = keycloak.tokenParsed.exp - Math.floor(Date.now() / 1000);

  if (expiresIn > 0) {
    const refreshTime = (expiresIn - 60) * 1000;

    setTimeout(() => {
      keycloak.refreshToken().then((refreshed: boolean) => {
        if (refreshed) {
          tokenManager.setAccessToken(keycloak.token || '');

          if (keycloak.refreshToken) {
            tokenManager.setRefreshToken(keycloak.refreshToken);
          }

          setupTokenRefresh(keycloak);
        }
      });
    }, refreshTime);
  }
}
```

Cơ chế này đặt lịch refresh trước khi access token hết hạn khoảng 60 giây.

### 9.3. Interval refresh mỗi 60 giây

Trong `main.tsx`, app gọi:

```ts
updateTokenInterval();
```

Hàm này nằm trong `keycloak.ts`:

```ts
export const updateTokenInterval = () => {
  setInterval(() => {
    keycloak.updateToken(70).then((refreshed) => {
      if (refreshed) {
        tokenManager.setAccessToken(keycloak.token || '');
      }
    }).catch(() => {
      console.error('Failed to refresh token');
    });
  }, 60000);
};
```

Ý nghĩa:

- Mỗi 60 giây kiểm tra token.
- Nếu token còn dưới 70 giây thì refresh.
- Nếu refresh thành công thì cập nhật access token trong localStorage.

### 9.4. Refresh khi API trả 401

Trong Axios response interceptor:

```ts
if (error.response?.status === 401 && !originalRequest._retry) {
  return handleRefreshToken(originalRequest);
}
```

Hàm xử lý nằm ở:

```ts
src/shared/utils/refreshToken.ts
```

Nó lấy refresh token từ localStorage:

```ts
const refreshToken = tokenManager.getRefreshToken();
```

Sau đó gọi backend refresh endpoint:

```ts
axios.post(
  `${import.meta.env.VITE_API_URL}${REFRESH_TOKEN_URL}`,
  JSON.stringify({ refreshToken }),
  {
    headers: { 'Content-Type': 'application/json' },
  }
)
```

Nếu refresh thành công:

```ts
tokenManager.setAccessToken(data.data.accessToken);
tokenManager.setRefreshToken(data.data.refreshToken);

originalRequest.headers['Authorization'] = 'Bearer ' + data.data.accessToken;

resolve(axiosClient(originalRequest));
```

Request cũ sẽ được retry với access token mới.

## 10. Queue xử lý nhiều request cùng bị 401

Trong `refreshToken.ts`, có biến:

```ts
let isRefreshing = false;
let failedQueue: IFailedQueue[] = [];
```

Nếu đang refresh mà có request khác cũng bị 401:

```ts
if (isRefreshing) {
  return new Promise(function (resolve: any, reject: any) {
    failedQueue.push({ resolve, reject });
  })
    .then((token) => {
      if (originalRequest.headers) {
        originalRequest.headers.Authorization = 'Bearer ' + token;
      }

      return axiosClient(originalRequest);
    })
    .catch((err) => err);
}
```

Sau khi refresh xong, queue được xử lý:

```ts
processQueue(null, data.data.accessToken);
```

Mục đích là tránh việc nhiều API cùng gọi refresh token song song.

## 11. Khi refresh token thất bại

Nếu backend refresh không trả data:

```ts
if (!data?.data) {
  tokenManager.removeAccessToken();
  tokenManager.removeRefreshToken();
  window.location.href = ADMIN_LOGIN_ROUTE;
  return;
}
```

Nếu request refresh bị lỗi:

```ts
tokenManager.removeAccessToken();
tokenManager.removeRefreshToken();
window.location.href = ADMIN_LOGIN_ROUTE;
```

Người dùng sẽ bị chuyển về trang login.

## 12. Xóa token / logout

Trong `tokenManager.ts` có hàm:

```ts
const removeAllToken = (): void => {
  localStorage.clear();
};
```

Hàm này hiện đang xóa toàn bộ localStorage, không chỉ token.

Nó được gọi ở:

```text
src/shared/utils/keycloak.ts
src/shared/components/layouts/AppHeader.tsx
```

> [!WARNING]
> `removeAllToken()` hiện dùng `localStorage.clear()`, nên có thể xóa cả các giá trị không phải token như `language`, `layout`, `menu`.

## 13. Tóm tắt flow tổng thể

```mermaid
flowchart TD
  A[App start: main.tsx] --> B[initKeycloak]
  B --> C[Read accessToken and refreshToken from localStorage]
  C --> D[Keycloak init with check-sso]
  D --> E{Authenticated?}
  E -->|Yes| F[Save accessToken, refreshToken, idToken, roles]
  E -->|No| G[Set fallback role for testing]
  F --> H[Setup token refresh]
  G --> I[Render app]
  H --> I[Render app]
  I --> J[API request via axiosClient]
  J --> K[Attach Authorization Bearer token]
  K --> L{API returns 401?}
  L -->|No| M[Return response]
  L -->|Yes| N[handleRefreshToken]
  N --> O[Call refresh endpoint with refreshToken]
  O --> P{Refresh success?}
  P -->|Yes| Q[Save new accessToken and refreshToken]
  Q --> R[Retry original request]
  P -->|No| S[Remove token and redirect login]
```

## 14. Nhận xét kỹ thuật

### Điểm đang ổn

- Có `tokenManager` tập trung để quản lý token.
- Token được reuse khi reload app.
- Request qua `axiosClient` tự động gắn Bearer token.
- Có refresh khi API trả 401.
- Có queue để tránh refresh song song quá nhiều lần.
- Production có mã hóa token trước khi lưu localStorage.

### Điểm cần lưu ý

- Development đang lưu token plain text.
- DES encryption ở frontend không phải bảo mật tuyệt đối.
- Refresh token đang có nhiều cơ chế cùng lúc:
  - `keycloak.onTokenExpired`
  - `setTimeout` refresh trước hạn
  - `updateTokenInterval`
  - Axios 401 refresh qua backend
- `removeAllToken()` đang xóa toàn bộ localStorage.
- Fallback role đang bật cho testing, không nên giữ khi production.

## 15. Khuyến nghị trước production

- Bỏ fallback role tạm thời.
- Không dùng `localStorage.clear()` cho logout; chỉ xóa các key liên quan token/auth.
- Cân nhắc thống nhất lại một chiến lược refresh token chính để tránh refresh trùng lặp.
- Kiểm tra lại `VITE_DES_ENCRYPT_KEY` trong môi trường deploy.
- Đảm bảo API refresh token và Keycloak refresh không xung đột nhau.
