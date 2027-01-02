# kx2847

A static page published with GitHub Pages at <https://krishnadeshmukh07.github.io/kx2847/>.

`index.html` is encrypted in the browser: AES-256-GCM with a key derived from the page password using PBKDF2-SHA-256 (600,000 iterations). The file contains only the ciphertext and the unlock form. The password is not stored in this repository and cannot be recovered from it; the page asks for it and decrypts locally, with no network requests.
