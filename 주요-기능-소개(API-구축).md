# 📌 API 구축
---


## 📄 API 전체 구조
- User / Guardian (CRUD) API<br>
- Walker 관리 API<br>
- HeartRate API<br>
- Accelerometer API<br>
- GPS API<br>
- ActivityTime API<br>
- Obstacle / Pothole 최신 조회 API<br>
- profile API<br>
- report API<br>
- fall_alert API <br>

모든 API는 Swagger 자동 문서화(/docs)로 제공된다.

---


## ⌨️ code
<details>
<summary>main.py</summary>

```
# 사용자 추가
@app.post("/users/", response_model=UserResponse)
async def create_user(user: UserCreate, db: AsyncSession = Depends(get_db)):
    # 중복 검사
    existing_user = await db.execute(select(User).where(User.user_id == user.user_id))
    if existing_user.scalar():
        raise HTTPException(status_code=400, detail="User already exists")

    # 사용자 추가
    new_user = User(user_id=user.user_id, name=user.name, contact=user.contact, birth=user.birth)
    db.add(new_user)
    await db.commit()
    await db.refresh(new_user)
    return new_user

# 모든 사용자 조회
@app.get("/users/", response_model=list[UserResponse])
async def read_users(db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User))
    users = result.scalars().all()
    return users

# 특정 사용자 조회
@app.get("/users/{user_id}", response_model=UserResponse)
async def read_user(user_id: str, db: AsyncSession = Depends(get_db)):
    result = await db.execute(select(User).where(User.user_id == user_id))
    user = result.scalar()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

# 사용자 정보 수정
@app.put("/users/{user_id}", response_model=UserResponse)
async def update_user(user_id: str, user: UserCreate, db: AsyncSession = Depends(get_db)):
    # 사용자 존재 여부 확인
    result = await db.execute(select(User).where(User.user_id == user_id))
    existing_user = result.scalar()
    if not existing_user:
        raise HTTPException(status_code=404, detail="User not found")

    # 사용자 정보 수정
    await db.execute(
        update(User)
        .where(User.user_id == user_id)
        .values(name=user.name, contact=user.contact, birth=user.birth)
    )
    await db.commit()

    # 수정된 사용자 반환
    updated_user = await db.execute(select(User).where(User.user_id == user_id))
    return updated_user.scalar()

# 사용자 삭제
@app.delete("/users/{user_id}", response_model=dict)
async def delete_user(user_id: str, db: AsyncSession = Depends(get_db)):
    # 사용자 존재 여부 확인
    result = await db.execute(select(User).where(User.user_id == user_id))
    user = result.scalar()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")

    # 사용자 삭제
    await db.execute(delete(User).where(User.user_id == user_id))
    await db.commit()
    return {"message": f"User {user_id} deleted successfully"}


```
</details>

## 🔎 View
<details>
<summary>Link</summary>

[API 명세서 노션 링크](https://www.notion.so/API-26dfaf4155708017aa17d894b215d399?source=copy_link)


<img width="1372" height="814" alt="image" src="https://github.com/user-attachments/assets/b2ad0508-7937-426d-afd1-84403f831701" />


</details>


