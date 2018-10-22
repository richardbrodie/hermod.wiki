Welcome to the hermod wiki!

pub fn start_fetch_loop<F: Send>(
  5     state: Arc<Mutex<Vec<String>>>,
  6     interval: u64,
  7     mut func: F,
  8 ) -> impl Future<Item = (), Error = ()>
  9 where
 10     F: FnMut(Feed) + Clone + Copy,
 11 {
 12     Interval::new_interval(Duration::from_secs(interval))
 13     ¦   .for_each(move |_| {
 14     ¦   ¦   println!("looping");
 15     ¦   ¦   let url = "https://feeds.feedburner.com/cyclingtipsblog/TJog".to_owned();
 16     ¦   ¦   fetch_feed(url)
 17     ¦   ¦   ¦   // .map_err(|e| format!("Looping feeds error: {:?}", e))
 18     ¦   ¦   ¦   .and_then(|feed| ok(println!("feed: {}", feed.channel.title)))
 19     ¦   }).map_err(|e| format!("delay errored; err={:?}", e))
 20     // })
 21     // Interval::new_interval(Duration::from_secs(interval))
 22     //     .for_each(move |_| {
 23     //         let state = state.lock().unwrap().clone();
 24     //         iter_ok(state).for_each(move |url| {
 25     //             // ok(url).and_then(move |s| ok(println!("s: {}", s)))
 26     //             fetch_feed(url).and_then(move |feed| ok(func(feed)))
 27     //         })
 28     //     }).map_err(|e| panic!("delay errored; err={:?}", e))
 29 }