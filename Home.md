# Hi
## Step 1:
<br/>


--The first thing you need to do is making sure MySQL is well installed (through xampp for example) and then we will proceed to the creation of the data base.<br/>
**-Create a MySQL database called user-accounts.**_<br/>
_**-We will create the roles table first:**_<br/>

<br/>
CREATE TABLE `roles` (<br/>
&nbsp;&nbsp;&nbsp; `id` int(11) NOT NULL AUTO_INCREMENT,<br/>
&nbsp;&nbsp;&nbsp; `name` varchar(255) NOT NULL,<br/>
&nbsp;&nbsp;&nbsp;`description` text NOT NULL,<br/>
&nbsp;&nbsp;&nbsp; PRIMARY KEY (`id`)<br/>
)
<br/>

-**_Then we will create the users table:_**<br/>

<br/>
CREATE TABLE `users`(<br/>
   &nbsp;&nbsp;&nbsp; `id` INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,<br/>
   &nbsp;&nbsp;&nbsp; `role_id` INT(11) DEFAULT NULL,<br/>
   &nbsp;&nbsp;&nbsp; `username` VARCHAR(255) UNIQUE NOT NULL,<br/>
   &nbsp;&nbsp;&nbsp; `email` VARCHAR(255) UNIQUE NOT NULL,<br/>
    &nbsp;&nbsp;&nbsp;`password` VARCHAR(255) NOT NULL,<br/>
   &nbsp;&nbsp;&nbsp; `profile_picture` VARCHAR(255) DEFAULT NULL,<br/>
   &nbsp;&nbsp;&nbsp; `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,<br/>
   &nbsp;&nbsp;&nbsp; `updated_at` TIMESTAMP NOT NULL DEFAULT '0000-00-00 00:00:00',<br/>
    &nbsp;&nbsp;&nbsp;CONSTRAINT `users_ibfk_1` FOREIGN KEY(`role_id`) REFERENCES `roles`(`id`) ON DELETE SET NULL ON UPDATE NO ACTION<br/>
)<br/>
<br/>

_**-Next, we will make some modifications :**_ <br/>

If you are using PHPMyAdmin, you can do this step by clicking on the structure tab on users table, then relation view table, and then finally filling this form like this:<br/>

![](http://codewithawa.com/assets/post_images/cwa_user_accounts_management_6.png.2018-07-07.1530956859.png)<br/>

**_Otherwise, you can execute these SQL queries once for all to avoid manual modification:_**<br/>

_**-- Database: `user-accounts`**_<br/>
_**-- Table structure for table `permissions`**_<br/><br/>
`
CREATE TABLE `permissions` (
  `id` int(11) NOT NULL,
  `name` varchar(255) NOT NULL,
  `description` text NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


_**-- Table structure for table `permission_role`**_

CREATE TABLE `permission_role` (
  `id` int(11) NOT NULL,
  `role_id` int(11) NOT NULL,
  `permission_id` int(11) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;


_**-- Table structure for table `roles`**_

CREATE TABLE `roles` (
  `id` int(11) NOT NULL,
  `name` varchar(255) NOT NULL,
  `description` text NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

_**-- Dumping data for table `roles`**_

INSERT INTO `roles` (`id`, `name`, `description`) VALUES
(1, 'Admin', 'Has authority of users and roles and permissions.'),
(2, 'Author', 'Has full authority of own posts'),
(3, 'Editor', 'Has full authority over all posts');

_**-- Table structure for table `users`**_

CREATE TABLE `users` (
  `id` int(11) NOT NULL,
  `role_id` int(11) DEFAULT NULL,
  `username` varchar(255) NOT NULL,
  `email` varchar(255) NOT NULL,
  `password` varchar(255) NOT NULL,
  `profile_picture` varchar(255) DEFAULT NULL,
  `created_at` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `updated_at` timestamp NOT NULL DEFAULT '0000-00-00 00:00:00'
) ENGINE=InnoDB DEFAULT CHARSET=latin1;

_**-- Dumping data for table `users`**_

INSERT INTO `users` (`id`, `role_id`, `username`, `email`, `password`, `profile_picture`, `created_at`, `updated_at`) VALUES
(1, NULL, 'test', 'test@test.com', '$2y$10$P66JLYsjFpgfju51LPGweu3Q9zBRWipPVz1ufQwchnwuZT7v.jQFK', NULL, '2019-05-08 22:17:24', '0000-00-00 00:00:00'),
(2, 1, 'admin', 'admin@admin.admin', '$2y$10$qNwv3ChAofzJKyZGJtzZZugZWeBGii2v/xBvrW8bqc6WLccwQHeim', NULL, '2019-05-08 21:38:16', '0000-00-00 00:00:00'),
(3, 2, 'user', 'user@user.user', '$2y$10$9Det5DwQnGYsEM4ZplDcDuMx2ioi.ygoCW8o6mZmJFt9rwYMuPHm2', NULL, '2019-05-08 21:41:35', '0000-00-00 00:00:00'),
(4, 1, 'admin1', 'admin1@admin1.admin1', '$2y$10$kBXPLr/4wS2TIeWeEK34ducIF/4EeIKQV8XQuY4S0oi7a.8jentbu', NULL, '2019-05-08 21:42:06', '0000-00-00 00:00:00'),
(5, NULL, 'user0', 'user0@user0.user0', '$2y$10$gkhZNvhD53yzVIB6GWKRY.iTL1Vh7z.wctGbWlyGyiADscq7CO6mK', NULL, '2019-05-08 23:24:39', '0000-00-00 00:00:00');

_**-- Indexes for dumped tables**_
_**-- Indexes for table `permissions`**_

ALTER TABLE `permissions`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `name` (`name`);

_**-- Indexes for table `permission_role`**_

ALTER TABLE `permission_role`
  ADD PRIMARY KEY (`id`),
  ADD KEY `role_id` (`role_id`),
  ADD KEY `permission_id` (`permission_id`);

_**-- Indexes for table `roles`**_

ALTER TABLE `roles`
  ADD PRIMARY KEY (`id`);

_**-- Indexes for table `users`**_

ALTER TABLE `users`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `username` (`username`),
  ADD UNIQUE KEY `email` (`email`),
  ADD KEY `role_id` (`role_id`);

_**-- AUTO_INCREMENT for dumped tables**_
_**-- AUTO_INCREMENT for table `permissions`**_

ALTER TABLE `permissions`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

_**-- AUTO_INCREMENT for table `permission_role`**_

ALTER TABLE `permission_role`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

_**-- AUTO_INCREMENT for table `roles`**_

ALTER TABLE `roles`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;

_**-- AUTO_INCREMENT for table `users`**_

ALTER TABLE `users`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=6;

_**-- Constraints for dumped tables**_
_**-- Constraints for table `permission_role`**_

ALTER TABLE `permission_role`
  ADD CONSTRAINT `permission_role_ibfk_1` FOREIGN KEY (`role_id`) REFERENCES `roles` (`id`) ON DELETE CASCADE ON UPDATE CASCADE,
  ADD CONSTRAINT `permission_role_ibfk_2` FOREIGN KEY (`permission_id`) REFERENCES `permissions` (`id`);

_**-- Constraints for table `users`**_

ALTER TABLE `users`
  ADD CONSTRAINT `users_ibfk_1` FOREIGN KEY (`role_id`) REFERENCES `roles` (`id`) ON DELETE SET NULL ON UPDATE NO ACTION,
  ADD CONSTRAINT `users_ibfk_2` FOREIGN KEY (`role_id`) REFERENCES `roles` (`id`) ON DELETE SET NULL ON UPDATE NO ACTION;
COMMIT;`

_**I've added the full script with hashed passwords, but for you for the "admin" user, their password will be "admin" too and the same rule applies to "user" and the others.**_