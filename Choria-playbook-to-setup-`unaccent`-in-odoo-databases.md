In order for `unaccent` to work, the `unaccent` extension must be created in the odoo database.

The following playbook setup `unaccent` in all odoo databases.

```puppet
# A choria playbook to setup unaccent in odoo databases
plan example::setup_odoo_unaccent () {
  # Find nodes configuring odoo
  $nodes = choria::discover(
    discovery_method => 'mc',
    classes          => [
      'odoo',
    ],
  )

  # Find all databases
  $results = choria::run_playbook("choria::tasks::run",
    nodes  => $nodes,
    task   => 'odoo::databases_list',
    run_as => 'odoo',
    silent => true,
    inputs => {},
  )

  # Create the unaccent extension
  $results.each |$result| {
    $result['data']['stdout'].parsejson.each |$database, $_config| {
      warning("${result.host} ${database}")

      choria::run_playbook("choria::tasks::run",
        nodes  => [$result.host],
        task   => 'postgresql::sql',
        run_as => 'postgres',
        inputs => {
          database => $database,
          sql      => 'CREATE EXTENSION IF NOT EXISTS unaccent;',
          password => 'unused',
        },
      )
    }
  }
}
```