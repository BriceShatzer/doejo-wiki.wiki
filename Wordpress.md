## Uncached Functions  
WordPress core has a number of functions that, for various reasons, are uncached, which means that calling them will always result in an SQL query.  

Wordpress outlines them [on this page](https://vip.wordpress.com/documentation/caching/uncached-functions/) and includes a [helper file](https://vip-svn.wordpress.com/plugins/vip-do-not-include-on-wpcom/wpcom-caching.php) for their VIP sites which can be repurposed for non-VIP stites 