All endpoints need to be prefixed with `http://localhost:5000/api`

# Available endpoints

### `GET - /movies/popular`
Retrieves a list of popular movies.

Parameters:

| Name | Data type | Default value | Param type | Required | Description                                                          |
| ---- | :-------: | :-----------: | :--------: | :------: | -------------------------------------------------------------------- |
| max  |    int    |      10       |   query    |   :x:    | Defines the number of movies to return. Minimum value accepted is 5. |

Returns:

- OK (200): List of [full movie objects](#full-movie-model)

---

### `GET - /movies/names`

Parameters:

| Name | Data type |  Default value  | Param type | Required | Description                                                          |
| ---- | :-------: | :-------------: | :--------: | :------: | -------------------------------------------------------------------- |
| max  |    int    | total available |   query    |   :x:    | Defines the number of movies to return. Minimum value accepted is 5. |

Returns:

- OK (200): List of [simple movie objects](#simple-movie-model)

---

### `GET - /movies/recommend`
Given a movie title, it retrieves a list of recommended movies that you might like.

Parameters:

| Name  | Data type | Default value | Param type |      Required      | Description                                                          |
| ----- | :-------: | :-----------: | :--------: | :----------------: | -------------------------------------------------------------------- |
| title |  string   |     None      |   query    | :heavy_check_mark: | Movie name that will be used to get similar recommendations          |
| max   |    int    |       5       |   query    |        :x:         | Defines the number of movies to return. Minimum value accepted is 5. |

Returns:

- OK (200): List of [full movie objects](#full-movie-model)
- Bad Request (400): if title param is not provided, an error message is returned.

# Response models

### Full movie model

```
{
    id: int,
    title: string,
    imdb_id: string,
    genres: array of genres model,
    overview: string,
    vote_count: int,
    vote_average: float,
    score: float
}
```

### Simple movie model

```
{
    id: int,
    title: string,
    score: float
}
```

### Genre model

```
{
    id: int,
    name: string
}
```
