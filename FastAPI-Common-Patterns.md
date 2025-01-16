# FastAPI Common Patterns

## Models
Models are important because they allow us to structure data in the database.

The main tool we use to develop models is [SqlAlchemy](https://docs.sqlalchemy.org/en/20/orm/).

### Base Model
```python
from typing import Any
from datetime import datetime
from sqlalchemy.ext.declarative import declared_attr
from sqlalchemy import func, TIMESTAMP
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column


class Base(DeclarativeBase):
    id: Any
    __name__: str

    created_at: Mapped[datetime] = mapped_column(
        TIMESTAMP(timezone=True),
        server_default=func.CURRENT_TIMESTAMP(),
    )
    updated_at: Mapped[datetime] = mapped_column(
        TIMESTAMP(timezone=True),
        server_default=func.CURRENT_TIMESTAMP(),
        onupdate=func.CURRENT_TIMESTAMP(),
    )

    # Generate __tablename__ automatically
    @declared_attr
    def __tablename__(cls) -> str:
        return cls.__name__.lower()
```

This `Base` class is inherited by every single model we create and it contains "base" attributes that every model should contain.

### Developing Models

When developing your models, follow this common pattern using [Declarative Mapping](https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html#orm-declarative-mapping)

```python
from app.db.base_class import Base
from sqlalchemy.orm import Mapped, mapped_column, relationship

class Parent(Base)
    __tablename__ = "parents"

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    
    foo: Mapped[str]

    child: Mapped["Child"] = relationship(
        back_populates="parent"
    )

class Child(Base)
    __tablename__ = "children"

    id: Mapped[int] = mapped_column(primary_key=True, index=True)
    
    foo: Mapped[str]
    parent_id: Mapped[int] = mapped_column(ForeignKey("parents.id")) # reference the table name (parents)

    parent: Mapped["Parent"] = relationship(
        back_populates="child" # This is a reference to the `child` attribute in `Parent`
    )

```
This example shows how to define a one-to-many relationship. You can see how to define other types of relationships [here](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html)

## Schemas

Schemas are important for our APIs as they validate, and serialize data going in and out of our APIs. Schemas are also important for our API documentation generation.

We use [Pydantic](https://docs.pydantic.dev/latest/) as the standard to develop all of our schemas.

### Developing Schemas
Referencing our `Child` and `Parent` models, the common pattern for developing schemas is as follows:

#### parent.py
```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict
from .child import Child

# Base schema to provide properties necessary for creation and updating
class ParentBase(BaseModel):
    foo: str | None = None


# Implements base schema making `foo` required
class ParentCreate(ParentBase):
    foo: str


# Implements base schema but leaves `foo` as optional
class ParentUpdate(ParentBase):
    pass


# Implements base schema along with attributes included in resource model
class ParentInDBBase(ParentBase):
    model_config = ConfigDict(from_attributes=True) # This ensures that the schema picks up attributes from the database model

    id: int
    child: Child # Use the `Child` schema
    created_at: datetime
    updated_at: datetime


# Implements the above schema. Serves as the visual schema to be used for serialization of existing Parent models.
class Parent(ParentInDBBase):
    pass

```

#### child.py
```python
from datetime import datetime
from pydantic import BaseModel, ConfigDict
from .parent import Parent

# Base schema to provide properties necessary for creation and updating
class ChildBase(BaseModel):
    foo: str | None = None


# Implements base schema making `foo` required
class ChildCreate(ChildBase):
    foo: str


# Implements base schema but leaves `foo` as optional
class ChildUpdate(ChildBase):
    pass


# Implements base schema along with attributes included in resource model
class ChildInDBBase(ChildBase):
    model_config = ConfigDict(from_attributes=True) # This ensures that the schema picks up attributes from the database model

    id: int
    parent_id: int
    parent: Parent # Use the `Parent` schema
    created_at: datetime
    updated_at: datetime


# Implements the above schema. Serves as the visual schema to be used for serialization of existing Child models.
class Child(ChildInDBBase):
    pass

```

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

DbDep = Annotated[Session, Depends(get_db)]
```

Another common pattern you will see is dependencies for resources. This is useful as you only have to write the logic once for retrieving a resource that is either being returned, or mutated. An example of what this looks like is:

```python
def get_resource_or_404(
    id: int, db: DbDep
) -> models.Resource:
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

ResourceOr404 = Annotated[models.Resource, Depends(get_resource_or_404)]
```

One last common dependency in our API is for getting the user trying to access the api:

```python
def get_current_active_user(
    current_user: CurrentUserDep,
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

CurrentActiveUser = Annotated[models.User, Depends(get_current_active_user)]
```

This dependency uses another dependency that is injected inside of this called `get_current_user`:

```python
def get_current_user(
    db: DbDep, token: Annotated[str, Depends(reusable_oauth2)]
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

CurrentUserDep = Annotated[models.User, Depends(get_current_user)]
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
    db: DbDep,
    resource: ResourceOr404,
    current_user: CurrentActiveUser,
) -> Any:
    """
    Retrieve resource by id. (Admin, User)
    """

    return resource
```
As you can see, this endpoint makes use of the three annotated dependencies being injected that were previously referenced, `DbDep`, `ResourceOr404`, and `CurrentActiveUser`.

### Creating a Resource
```python
@router.post("", response_model=schemas.Resource)
def create_resource(
    *,
    db: DbDep,
    resource_in: schemas.ResourceCreate,
    current_user: CurrentActiveUser,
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
    db: DbDep,
    resource_in: schemas.ResourceCreate,
    resource_to_update: ResourceOr404,
    current_user: CurrentActiveUser,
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
    db: DbDep,
    resource_to_delete: ResourceOr404,
    current_user: CurrentActiveUser,
):
    """
    Delete a resource
    """

    crud.resource.remove(db, id=resource_to_delete.id)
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

It is also worth mentioning that you can implement over the functions that exist in `CRUDBase`

```python
class CRUDResource(CRUDBase[Resource, ResourceCreate, ResourceUpdate]):

    def create(
        self, db: Session, *, obj_in: ResourceCreate, parent_id: int
    ) -> Resource:
        ...
    
resource = CRUDResource(Resource)
```

In this case, you are still able to call `create` from `CRUDBase` inside any of the implemented CRUDBase classes by doing the following

```python
super().create(...)
```
