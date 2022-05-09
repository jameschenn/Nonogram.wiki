![Nonogram](https://user-images.githubusercontent.com/73676915/167506317-166e093b-a97f-4f89-8f77-4d3cdfb27273.png)

### `Users`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null, |
| username  | string  | not null, unique |
| firstName  | string  | not null |
| lastName  | string  | not null |
| email  | string  | not null, unique |
| hashedPassword  | string  | not null |
| bio  | string  | |
| profilePic  | string  | |
| private  | boolean  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

### `Follows`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null |
| followerId  | integer  | not null |
| followedId  | integer  | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

### `Images`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null |
| userId  | integer  | not null |
| imageUrl  | string  | not null |
| caption  | string  |  |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

### `Comments`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null |
| userId  | integer  | not null |
| imageId  | integer  | not null |
| comment  | string  |  |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

### `Likes`
| Column Name  | Column Type | Constraints |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, not null |
| imageId  | integer  |  |
| userId  | integer  |  |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |

