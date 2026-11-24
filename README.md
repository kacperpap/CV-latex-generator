**Build the PDF in a temporary Docker container**

```sh
docker run --rm --network none --user "$(id -u):$(id -g)" \
  -v /home/kacperpap/repositories/CV-latex:/cv -w /cv \
  texlive/texlive:latest-small \
  sh -ec 'TEXMFCACHE=/tmp lualatex -halt-on-error -interaction=nonstopmode -output-directory=/tmp /cv/CV.tex && cp /tmp/CV.pdf /cv/CV.pdf'
```
