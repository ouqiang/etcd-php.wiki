# Auth-Role-User
```php
$client = new \Etcd\Client();
```

## AuthEnable
```php
$client->authEnable();
```

```protobuf
message AuthEnableRequest {
}

message AuthEnableResponse {
  ResponseHeader header = 1;
}
```

## AuthDisable
```php
$client->authDisable();
```

```protobuf
message AuthDisableRequest {
}

message AuthDisableResponse {
  ResponseHeader header = 1;
}
```

## Authenticate
```php
$client->authenticate('user', 'password');
```

```protobuf
message AuthenticateRequest {
  string name = 1;
  string password = 2;
}

message AuthenticateResponse {
  ResponseHeader header = 1;
  // token is an authorized token that can be used in succeeding RPCs
  string token = 2;
}
```

## AddRole
```php
$client->addRole('admin');
```

```protobuf
message AuthRoleAddRequest {
  // name is the name of the role to add to the authentication system.
  string name = 1;
}

message AuthRoleAddResponse {
  ResponseHeader header = 1;
}

```

## GetRole

```php
$client->getRole('admin');
```

```protobuf
message AuthRoleGetRequest {
  string role = 1;
}

message AuthRoleGetResponse {
  ResponseHeader header = 1;

  repeated authpb.Permission perm = 2;
}
```


## DeleteRole

```php
$client->deleteRole('admin');
```

```protobuf
message AuthRoleDeleteRequest {
  string role = 1;
}

message AuthRoleDeleteResponse {
  ResponseHeader header = 1;
}
```

## RoleList

```php
$client->roleList();
```

```protobuf
message AuthRoleListRequest {
}


message AuthRoleListResponse {
  ResponseHeader header = 1;

  repeated string roles = 2;
}
```

## AddUser
```php
$client->addUser('user', 'password');
```

```protobuf
message AuthUserAddRequest {
  string name = 1;
  string password = 2;
}

message AuthUserAddResponse {
  ResponseHeader header = 1;
}
```

## GetUser
```php
$client->getUser('root');
```

```protobuf
message AuthUserGetRequest {
  string name = 1;
}

message AuthUserGetResponse {
  ResponseHeader header = 1;

  repeated string roles = 2;
}
```

## DeleteUser
```php
$client->DeleteUser('root');
```

```protobuf
message AuthUserDeleteRequest {
  // name is the name of the user to delete.
  string name = 1;
}

message AuthUserDeleteResponse {
  ResponseHeader header = 1;
}
```

## ChangeUserPassword
```php
$client->changeUserPassword('root', 'new password');
```

```protobuf
message AuthUserChangePasswordRequest {
  // name is the name of the user whose password is being changed.
  string name = 1;
  // password is the new password for the user.
  string password = 2;
}

message AuthUserChangePasswordResponse {
  ResponseHeader header = 1;
}
```

## UserList
```php
$client->userList();
```

```protobuf
message AuthUserListRequest {
}

message AuthUserListResponse {
  ResponseHeader header = 1;

  repeated string users = 2;
}
```

## GrantUserRole
```php
$client->grantUserRole('root', 'root')
```

```protobuf
message AuthUserGrantRoleRequest {
  // user is the name of the user which should be granted a given role.
  string user = 1;
  // role is the name of the role to grant to the user.
  string role = 2;
}

message AuthUserGrantRoleResponse {
  ResponseHeader header = 1;
}
```

## RevokeUserRole
```php
$client->grantUserRole('root', 'root')
```

```protobuf
message AuthUserRevokeRoleRequest {
  string name = 1;
  string role = 2;
}

message AuthUserRevokeRoleResponse {
  ResponseHeader header = 1;
}
```

## GrantRolePermission
```php
$client->grantRolePermission('root', \Etcd\Client::PERMISSION_READWRITE, 'redis')
```

```protobuf
message AuthRoleGrantPermissionRequest {
  // name is the name of the role which will be granted the permission.
  string name = 1;
  // perm is the permission to grant to the role.
  authpb.Permission perm = 2;
}

// Permission is a single entity
message Permission {
  enum Type {
    READ = 0;
    WRITE = 1;
    READWRITE = 2;
  }
  Type permType = 1;

  bytes key = 2;
  bytes range_end = 3;
}


message AuthRoleGrantPermissionResponse {
  ResponseHeader header = 1;
}
```

## RevokeRolePermission
```php
$client->revokeRolePermission('root', 'redis')
```

```protobuf
message AuthRoleRevokePermissionRequest {
  string role = 1;
  string key = 2;
  string range_end = 3;
}

message AuthRoleRevokePermissionResponse {
  ResponseHeader header = 1;
}
```