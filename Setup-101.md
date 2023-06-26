## Configure Database Schema

```sql
create table `user` (
    id int not null auto_increment,
    username varchar(20) not null,
    email varchar(50) not null,
    password varchar(64) not null,
    primary key (id)
);

create table `role` (
    id int not null auto_increment,
    name varchar(20) not null,
    primary key (id)
);

create table `users_roles` (
    `user_id` int not null,
    `role_id` int not null,
    key `user_fk_idx` (`user_id`),
    key `role_fk_idx` (`role_id`),
    constraint `role_fk` foreign key (`role_id`) references `role` (`id`),
    constraint `user_fk` foreign key (`user_id`) references `user` (`id`)
);
```

## Create User Accounts

Run the unit tests in `src/test/java` directory, named `RoleRepositoryTest.java` and `UserRepositoryTest`.