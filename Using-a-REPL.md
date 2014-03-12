Using [Devel::REPL](https://metacpan.org/pod/Devel::REPL), you can query the models interactively like so (assuming you've run `re.pl` from your community-platform project directory):

```perl
$ use lib 'lib';

$ use DDGC;

$ my $schema = DDGC->new()->db;

$ my $r = $schema->resultset('Event::Notification::Group')->prefetch_all->search_rs( { 'user_notification.users_id' => 1 } )

$ $r->first->group_context
DDGC::DB::Result::Token::Domain
```

I keep a minimal reasonable [repl.rc in my dotfiles repo](https://github.com/jbarrett/dotfiles/blob/master/.re.pl/repl.rc).