Torrent RW

PHP version 8.2+

1) Features:
- Decode torrent file or data
- Build torrent from source folder/file(s) -> SHA-1 v1 & SHA-256 v2 hash (BitTorrent v2)
- Silent Exception error system

2) Usage example
```php
require_once 'Torrent.php';
 
// get torrent infos
$torrent = new Torrent( './test.torrent' );
echo '<br>private: ', $torrent->is_private() ? 'yes' : 'no',
  '<br>announce: ', $torrent->announce(),
  '<br>name: ', $torrent->name(),
  '<br>comment: ', $torrent->comment(),
  '<br>piece_length: ', $torrent->piece_length(),
  '<br>size: ', $torrent->size( 2 ),
  '<br>hash info: ', $torrent->hash_info() - SHA-1 v1 hash (40 characters),
  '<br>hash info v2: ', $torrent->hash_info_v2() - SHA-256 v2 hash (64 characters) (BitTorrent v2),
  '<br>hash info deluge: ', $torrent->hash_info_deluge() - SHA-256 v2 hash (40 characters) (BitTorrent v2),
  '<br>stats: ';
var_dump( $torrent->scrape() );
echo '<br>content: ';
var_dump( $torrent->content() );
echo '<br>source: ',
  $torrent;
 
// get magnet link (hybrid: v1 + v2)
$torrent->magnet(); // use $torrent->magnet( false ); for a raw URL
 
// get a legacy-compatible v1 magnet (for example, rTorrent 0.9.8)
$torrent->magnet_v1(); // use $torrent->magnet_v1( false ); for a raw URL
 
// create torrent
$torrent = new Torrent( array( 'test.mp3', 'test.jpg' ), 'http://torrent.tracker/announce' );
$torrent->save('test.torrent'); // save a v1 torrent (default)
 
// create a hybrid v1+v2 torrent (piece length is still specified in KiB)
$torrent = new Torrent( './my-folder', 'http://torrent.tracker/announce', 256, true );
$torrent->save('hybrid.torrent');
 
// modify torrent
$torrent->announce('http://alternate-torrent.tracker/announce'); // add a tracker
$torrent->announce(false); // reset announce trackers
$torrent->announce(array('http://torrent.tracker/announce', 'http://alternate-torrent.tracker/announce')); // set tracker(s), it also works with a 'one tracker' array...
$torrent->announce(array(array('http://torrent.tracker/announce', 'http://alternate-torrent.tracker/announce'), 'http://another-torrent.tracker/announce')); // set tiered trackers
$torrent->comment('hello world');
$torrent->name('test torrent');
$torrent->is_private(true);
$torrent->httpseeds('http://file-hosting.domain/path/'); // BitTornado implementation
$torrent->url_list(array('http://file-hosting.domain/path/','http://another-file-hosting.domain/path/')); //
GetRight implementation
 
// print errors
if ( $errors = $torrent->errors() )
var_dump( $errors );
 
// send to user
$torrent->send();
</code>
```
