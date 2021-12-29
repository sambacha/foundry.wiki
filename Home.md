Welcome to the foundry wiki!


## make release

```sh
#!/usr/bin/env bash

#VERSION=${REF#"refs/tags/"}
VERSION=0.1.0
TARGET=darwin
DIST=`pwd`/dist

echo "Packaging foundry $VERSION for $TARGET..."

test -f Cargo.lock || cargo generate-lockfile

echo "Building foundry..."
#RUSTFLAGS="--deny warnings --codegen target-feature=+crt-static $TARGET_RUSTFLAGS" \
# --target $TARGET 
  cargo build --bin forge --release #--target $TARGET
EXECUTABLE=target/release/foundry

#if [[ $OS == windows-2016 ]]; then
#  EXECUTABLE=$EXECUTABLE.exe
#fi

echo "Copying release files..."
mkdir -p dist
cp \
  $EXECUTABLE \
  Cargo.lock \
  Cargo.toml \
  ForkTest.sol \
  LICENSE-APACHE \
  LICENSE-MIT \
  README.md \
  $DIST

cd $DIST
echo "Creating release archive..."\
    ARCHIVE=$DIST/foundry-$VERSION-$TARGET.tar.gz
    tar czf $ARCHIVE *


# windows
    ARCHIVE=$DIST/foundry-$VERSION-$TARGET.zip
    zip -r $ARCHIVE *


sleep 1 

exit 0
```