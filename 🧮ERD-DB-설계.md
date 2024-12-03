저희 **Licota 팀**은 **LICO**를 효율적이고 확장 가능한 데이터 관리를 위해 관계형 데이터베이스를 설계하였습니다. 아래는 서비스의 **ERD**와 핵심 엔티티 및 그들 간의 관계에 대한 상세한 설명입니다.

---

## ERD 📊
![ERD2](https://github.com/user-attachments/assets/abf77864-3f3c-4ec7-8160-4494a9105e2e)



---

## 주요 엔티티 설명

### 1. Users 테이블 (`users`) 👤

**설명**: 사용자 정보를 저장하는 테이블로, **스트리머**와 **시청자** 모두를 포함합니다.

**필드**

- `users_id` (**PK**): 사용자 고유 식별자입니다.
- `oauth_uid`: OAuth를 통해 인증된 사용자 ID입니다.
- `oauth_platform`: OAuth 플랫폼 종류입니다 (`naver`, `github`, `google`, `lico` 중 하나).
- `users_nickname`: 사용자의 닉네임입니다.
- `users_profile_image`: 프로필 이미지 URL입니다.
- `lives_id` (**FK**, **UNIQUE**): 사용자가 진행 중인 라이브의 ID입니다.
- `created_at`, `updated_at`, `deleted_at`: 레코드의 생성, 수정, 삭제 시간을 나타냅니다.

**관계**

- **일대일 (One-to-One)**: 각 사용자는 최대 하나의 라이브(`lives`)를 가질 수 있으며, 이는 `lives_id`를 통해 연결됩니다.
- **다대다 (Many-to-Many)**: 팔로우 관계를 나타내는 `follows` 테이블을 통해 다른 사용자와 다대다 관계를 가집니다.

**🌟 Nullable 이지만 Default 값이 있는 속성**

- `users_nickname`, `users_profile_image`은 **nullable**하지만 계정 생성 시 앱에서 **기본 값**을 넣어주고 있습니다.
    - `users_nickname` 예시: **우아한 참새 **, **용감한 돼지**, **호기심 많은 코끼리**

---

### 2. Lives 테이블 (`lives`) 🎥

**설명**: 라이브 방송에 대한 정보를 저장하는 테이블입니다.

**필드**

- `lives_id` (**PK**): 라이브 고유 식별자입니다.
- `categories_id` (**FK**): 라이브가 속한 카테고리의 ID입니다.
- `lives_name`: 라이브 방송의 제목입니다.
- `lives_description`: 라이브 방송의 설명입니다.
- `onair`: 방송 중인지 여부를 나타냅니다.
- `started_at`: 방송 시작 시간입니다.
- `channel_id`: 채널 고유 ID입니다.
- `streaming_key`: 스트리밍 키입니다.
- `viewers`: 현재 시청자 수입니다 (기본값은 0).
- `created_at`, `updated_at`, `deleted_at`: 레코드의 생성, 수정, 삭제 시간을 나타냅니다.

**관계**

- **다대일 (Many-to-One)**: 하나의 카테고리(`categories`)에 속하며, `categories_id`를 통해 연결됩니다.
- **일대일 (One-to-One)**: 하나의 사용자(`users`)와 연결되며, 각 라이브는 한 명의 스트리머에 의해 진행됩니다.

**🌟 Nullable 이지만 Default 값이 있는 속성**

- `lives_name`, `lives_description`, `categories_id`은 **nullable**하지만 계정 생성 시 **기본 값**을 넣어주고 있습니다.
    - `lives_name` 예시: **OOO의 라이브 방송**
    - `lives_description` 예시: **OOO의 라이브 방송입니다.**
    - `categories_id`: **4번** ID로 **일상** 카테고리가 기본 값입니다.

---

### 3. Categories 테이블 (`categories`) 📂

**설명**: 라이브 방송이 속한 카테고리 정보를 저장하는 테이블입니다.

**필드**

- `categories_id` (**PK**): 카테고리 고유 식별자입니다.
- `categories_name`: 카테고리 이름입니다.
- `categories_image`: 카테고리를 대표하는 이미지입니다.
- `created_at`, `updated_at`, `deleted_at`: 레코드의 생성, 수정, 삭제 시간을 나타냅니다.

**관계**

- **일대다 (One-to-Many)**: 여러 라이브(`lives`)를 가질 수 있으며, 각 라이브는 하나의 카테고리에 속합니다.

**특징**

- 저희 **LICO**는 카테고리를 **7가지**로 고정하여 관리하고 있습니다.
    - 예시: `categories_id = 1` **게임**

---

### 4. Follows 테이블 (`follows`) 🔄

**설명**: 사용자 간의 팔로우 관계를 나타내는 중간 테이블입니다.

**필드**

- `follower_id` (**PK**, **FK**): 팔로우를 하는 사용자의 ID입니다.
- `streamer_id` (**PK**, **FK**): 팔로우를 받는 스트리머의 ID입니다.

**관계**

- **다대다 (Many-to-Many)**: `users` 테이블과 자기 자신 간의 관계를 나타냅니다.
    - 한 사용자는 여러 스트리머를 팔로우할 수 있고, 한 스트리머는 여러 팔로워를 가질 수 있습니다.

---

## 테이블 간 관계 정리 🔗

### Users ↔ Lives

- **관계 유형**: 일대일 (One-to-One)
- **설명**: 각 스트리머는 하나의 라이브 방송을 진행할 수 있습니다. `users` 테이블의 `lives_id` 필드를 통해 연결되며, 이는 현재 진행 중인 라이브를 나타냅니다.

### Lives ↔ Categories

- **관계 유형**: 다대일 (Many-to-One)
- **설명**: 여러 라이브 방송이 하나의 카테고리에 속할 수 있습니다. `lives` 테이블의 `categories_id` 필드를 통해 카테고리와 연결됩니다.

### Users ↔ Follows ↔ Users

- **관계 유형**: 다대다 (Many-to-Many)
- **설명**: 팔로우 관계를 나타내며, `follows` 테이블을 통해 구현됩니다. 한 사용자는 여러 스트리머를 팔로우할 수 있고, 한 스트리머는 여러 팔로워를 가질 수 있습니다.

---

이상 저희 LICO의 데이터베이스 구조와 엔티티 간의 관계를 였습니다.😃