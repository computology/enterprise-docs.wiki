## Static Password or Password Reset?

If a password is omitted from an entry in `/etc/packagecloud/users.yml`, it will attempt mail that user a password reset link instead (make sure Mailer/SMTP is properly configured).

## Encrypting passwords

Passwords supplied in `/etc/packagecloud/users.yml` must be encrypted before being used. You can encrypt passwords using `packagecloud-ctl encrypt-password`.

  * `$ packagecloud-ctl encrypt-password password123`

## Adding users

To add a user, add a row to `/etc/packagecloud/users.yml` with their email and name.

   * `- {email: 'me@local.anctur.space', name: 'julio', password: '$2a$10$yi7irjvgHS8FA0pYUP3Yfuz6XoQlP9wZiGWA2RBM0uzxgFq4r8/Z6'}`

Run `packagecloud-ctl load-users` to apply the changes.

## Adding users as collaborators on repositories

To add a new or existing user as a collaborator, add a `collaborations` attribute on the user entry in `/etc/packagecloud/users.yml`. NOTE: The repository receiving the collaborator must already exist and it must be specified as `:user/:repo` in the `collaborations` array.

Options:
``` 
  email: 'me@local.anctur.space', 
  name: 'armando', password: '$2a$10$...', 
  collaborations: [":user/:repo"]`
```

Example:
   * `- {email: 'me@local.anctur.space', name: 'armando', password: '$2a$10$...', collaborations: ["packagecloud/enterprise"]}`

Run `packagecloud-ctl load-users` to apply the changes.

## Removing users

To remove a user, find their row in `/etc/packagecloud/users.yml` and add `action: delete`.

   * `- {email: 'me@local.anctur.space', name: 'julio', password: '$2a$10$...', action: delete}`

Run `packagecloud-ctl load-users` to apply the changes.
