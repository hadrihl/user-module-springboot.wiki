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
    `user_id` int(11) not null,
    `role_id` int(11) not null,
    key `user_fk_idx` (`user_id`),
    key `role_fk_idx` (`role_id`),
    constraint `role_fk` foreign key (`role_id`) references `role` (`role_id`),
    constraint `user_fk` foreign key (`user_id`) references `user` (`user_id`)
);
```