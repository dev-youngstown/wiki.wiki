# FastAPI Common Patterns

## Handling Dependencies 
Dependency Injection makes for more elegant code and follows the idea of DRY (Dont Repeat Yourself).

An example of a common dependency we use is a database session dependency that is injected in most endpoints.

```python
def get_db() -> Generator:
    try:
        db = SessionLocal()
        yield db
    finally:
        db.close()
```

Another common pattern you will see is dependencies for resources. This is useful as you only have to write the logic once for retrieving a resource that is either being returned, or mutated. An example of what this looks like is:

```python
def get_resource_or_404(
    id: int, db: Session = Depends(get_db)
) -> models.Location:
    """
    Get a resource by its id or raise a 404 error if it doesn't exist.

    Args:
        id (int): The id of the resource to get.
        db (Session): The database session.

    Returns:
        models.Resource: The existing resource with the given id.

    Raises:
        HTTPException: If the resource with the given id doesn't exist.
    """

    resource = crud.resource.get(db, id=id)
    if not resource:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Resource with the id {id} not found",
        )
    return resource
```

One last common dependency in our API is for getting the user trying to access the api:

```python
def get_current_active_user(
    current_user: models.User = Depends(get_current_user),
) -> models.User:
    """
    Get the current active user.

    Args:
        current_user (models.User): The current user.

    Returns:
        models.User: The current user if active.

    Raises:
        HTTPException: If the user is disabled.
    """

    if crud.user.is_disabled(current_user):
        raise HTTPException(status_code=400, detail="User has been disabled")
    return current_user
```

This dependency uses another dependency that is injected inside of this called `get_current_user`:

```python
def get_current_user(
    db: Session = Depends(get_db), token: str = Depends(reusable_oauth2)
) -> models.User:
    """
    Get the current user from the database using an access token.

    Args:
        db (Session): The database session.
        token (str): The access token to get the user from.

    Returns:
        models.User: The user that the token belongs to.

    Raises:
        HTTPException: If the token is invalid or the user doesn't exist.
    """

    if os.getenv("DEV_MODE"):
        return get_development_user(db)
    else:
        try:
            payload = jwt.decode(
                token, settings.SECRET_KEY, algorithms=[security.ALGORITHM]
            )
            token_data = schemas.TokenPayload(**payload)
        except (JWTError, ValidationError):
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail="Could not validate credentials",
            )
        user = crud.user.get(db, id=token_data.sub)
        if not user:
            raise HTTPException(status_code=404, detail="User not found")
        return user

```

## API Endpoints 
The API endpoints follow a pretty common pattern throughout the api. 

Usually the endpoint is decorated with 

```python
@router.post("", response_model=schemas.Resource)
```

followed by a function that handles the logic of the endpoint. 

### Retrieving a resource

```python
@router.get("/{id}", response_model=schemas.Resource)
def get_resource(
    *,
    db: Session = Depends(deps.get_db),
    resource: models.Resource = Depends(deps.get_resource_or_404),
    current_user: models.User = Depends(deps.get_current_active_user),
) -> Any:
    """
    Retrieve resource by id. (Admin, User)
    """

    return resource
```
As you can see, this endpoint makes use of the three dependencies being injected that were previously referenced, `get_db`, `get_resource_or_404`, and `get_current_active_user`.

### Creating a Resource
```python
@router.post("", response_model=schemas.Resource)
def create_resource(
    *,
    db: Session = Depends(deps.get_db),
    resource_in: schemas.ResourceCreate,
    current_user: models.User = Depends(deps.get_current_active_user),
) -> Any:
    """
    Create a new resource
    """

    return crud.resource.create(db, obj_in=resource_in)
```

### Updating a Resource
```python
@router.put("/{resource_id}", response_model=schemas.Resource)
def update_resource(
    *,
    db: Session = Depends(deps.get_db),
    resource_in: schemas.ResourceCreate,
    resource_to_update: models.Resource = Depends(deps.get_resource_or_404),
    current_user: models.User = Depends(deps.get_current_active_user),
) -> Any:
    """
    Update a resource
    """

    return crud.resource.update(db, db_obj=resource_to_update, obj_in=resource_in)
```

### Deleting a Resource
```python
@router.delete("/{resource_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_resource(
    *,
    db: Session = Depends(deps.get_db),
    resource_to_delete: models.Resource = Depends(deps.get_resource_or_404),
    current_user: models.User = Depends(deps.get_current_active_user),
):
    """
    Delete a resource
    """

    crud.resource.remove(db, id=resource_to_delete.id)
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```
>**Note**: We only respond with 204 No Content when deleting a resource. 

## Defining CRUD (Create, Read, Update, Delete) classes.

Our APIs come standard with a [Base CRUD class](https://github.com/dev-youngstown/project-template/blob/main/project-api/app/crud/v1/base.py) that can be used to easily implement CRUD for any resource. 

Extending the Base CRUD class for any resource can be done by

```python
class CRUDResource(CRUDBase[Resource, ResourceCreate, ResourceUpdate]):
   pass

resource = CRUDResource(Resource)
```

By creating this extended class you now have access to all functions of CRUD base.

Using the CRUD functions is as easy as 

```python
from app import crud

crud.resource.create(db, obj_in)
```

If there is a requirement that the base CRUD actions do not satisfy, these can easily be extended by writing functions inside of the CRUD class to satisfy these requirements.

```python
class CRUDResource(CRUDBase[Resource, ResourceCreate, ResourceUpdate]):

    def create_with_parent(
        self, db: Session, *, obj_in: ResourceCreate, parent_id: int
    ) -> Resource:
        db_obj = Resource(**obj_in.dict(), parent_id=parent_id)
        db.add(db_obj)
        db.commit()
        db.refresh(db_obj)
        return db_obj


resource = CRUDResource(Resource)
```

