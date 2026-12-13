# Breaking changes

Some updates require you to adjust your configuration. These breaking changes
are listed below, newest first.

The Docker image checks `LOST_CITY_RS_DEPLOY_VERSION` when its container
starts. Each breaking change raises the number that the image expects by one,
and thus prevents installations that lack the necessary adjustments from
starting.

To update across a version, first refresh your clone of this repository, as the
[updating your clone section](usage.md#updating-your-clone) describes, so you
have the new example Compose file to compare with.

Then apply every entry up to that version, and set
`LOST_CITY_RS_DEPLOY_VERSION` to that number in the `app` service in your
`compose.yaml`.

## Version 2 (2026-12-13)

Version 2 needs a change only if you run the game version `244` or `245.2`. For
the other versions, you only have to set `LOST_CITY_RS_DEPLOY_VERSION` to `2`
and can skip the rest of the instructions below.

Lost City RS replaced the database migrations of the versions `244` and `245.2`
with a new database schema. Neither Lost City RS nor lost-city-rs-deploy
provides an automatic migration for existing databases, so the container stops
with an error from Prisma, the migration tool Lost City RS uses.

If you accept losing the existing accounts, while still keeping the characters,
the easiest way is to start with a new, empty database:

1. Stop the container by running `docker compose down`.
2. Move the `db.sqlite*` files in `storage/database/` out of your clone. It is
   recommended to keep them as a backup.
3. Set `LOST_CITY_RS_DEPLOY_VERSION` to `2`, pull the new image by running
   `docker compose pull`, and start the container by running
   `docker compose up -d`. The `app` service then creates a new database.

The new database contains none of your existing accounts, but the characters in
`storage/data/players/` stay. On the first login with a previously used
username, an account is created automatically with the password entered there,
and the existing character is assigned to it.

If you want to keep passwords or other account data, you have to work out
yourself how to port them over.

## Version 1 (2026-10-04)

The relaunch replaced the history of this repository, so `git pull` fails in a
clone from before 2026-10-04. To update such a clone once, run `git fetch` and
then `git reset --hard origin/master` in it. That keeps your `compose.yaml` and
`storage/`, which Git ignores, but discards any edit you made to the
repository's own files. Otherwise, make a new clone of the repository and move
these over without replacing the repository's own files. Either way, `git pull`
works again afterwards.

Version 1 changes the example Compose file in several places, which would be
cumbersome to repeat by hand. Instead, it is recommended to start from a fresh
copy of it, and then re-apply your customizations there.

Version 1 brings these changes:

- The container now starts as root and switches to the UID and GID from
  `LOST_CITY_RS_UID` and `LOST_CITY_RS_GID`. Setting `user` instead stops the
  container with an error.
- The container now refuses to start when `LOST_CITY_RS_DEPLOY_VERSION` is
  missing or different.
- The example Compose file has a `check-deploy-version` service, which the
  [updating section](usage.md#updating) describes.

> [!NOTE]
> Changes from before version 1 are superseded, and you do not need to
> incorporate them into your configuration if you start from a fresh copy of
> the example Compose file. If you decide to keep and adjust your old file
> instead, compare it with the new example Compose file to find any other
> changes from before version 1 that you still have to make.
