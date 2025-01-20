The `ehttp` crate uses `ureq`, which just results in Connection Timeout.

I patched the crate to use `minreq`, but I don't know if that's the right solution in the long term.

For now, however, I will at least write how you can patch the crate yourself.

## Step 1: Clone it.

```sh
git clone https://github.com/emilk/ehttp
```

## Step 2: Make your crate use it

In your Workspace's `Cargo.toml`, if it exists, otherwise in your Crate's `Cargo.toml`

```rust
[patch.crates-io]
ring = {git = "https://github.com/briansmith/ring"}
ehttp = {path = PATH_TO_EHTTP_FROM_CARGO_TOML_GOES_HERE}
```

## Step 3: Edit the crate to use minreq

The crate is the `ehttp` folder within the `ehttp` repository.

Edit it's `Cargo.toml` to use minreq,
then go into the `src/native.rs` and change that function to use minreq.

Then, if you want to use the streaming feature (which you might want to considering the 3DS' slow WiFi):

Edit `src/streaming/native.rs` to use `minreq`'s `.send_lazy()`

You should now notice that suddenly, `egui_extras` with the `http` feature works! (as well as `ehttp` itself)