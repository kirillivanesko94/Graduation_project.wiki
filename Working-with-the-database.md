To work with databases in this project, the JpaRepository technology is used. In the classes and the necessary repositories is injected by means of creating a constructor.

The method List<AdEntity> findAllByUserId(int id) accesses the database to get all advertisements of user by it id.

The method List<CommentEntity> findAllByAdEntity_Pk(Integer adEntity_pk) accesses the database to get information about the comments of advertisement by it primary key.

The method Optional<UserEntity> findByEmail(String email) accesses the database to get user by it email.
