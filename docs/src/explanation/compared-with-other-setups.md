# Compared with a CUPS and scanservjs setup

The usual way to share a printer and a scanner in a home network is a CUPS server for printing
and a web front end for scanning, such as [scanservjs](https://github.com/sbs20/scanservjs).
This page compares what it costs to run that setup with what it costs to run recto, with numbers
measured on one machine. It does not rank the features: see
[Is recto for you?](https://github.com/AlixANNERAUD/recto#is-recto-for-you) for that.

Both setups need a CUPS server, so the comparison uses the same CUPS container in both:
`olbat/cupsd`, pinned by the digest that `compose.yml` uses. recto and scanservjs are the two
parts that differ.

## Summary

| | recto 0.1.4 and CUPS | CUPS and scanservjs 3.3.0 |
| --- | --- | --- |
| Containers | 2 | 2 |
| recto or scanservjs image, compressed download | 60.5 MB | 212.1 MB |
| recto or scanservjs image, unpacked | 158.6 MB | 645.8 MB |
| CUPS image, compressed download (same in both) | 216.7 MB | 216.7 MB |
| CUPS image, unpacked (same in both) | 681.0 MB | 681.0 MB |
| Both images, compressed download | 277.2 MB | 428.9 MB |
| Both images, unpacked | 839.6 MB | 1326.8 MB |
| Time until the web interface answers | 2.4 to 8.7 s (median 4.5 s, 3 runs) | 2.4 to 5.0 s (3 runs) and 21.0 s (1 earlier run, machine under heavy load) |
| Memory 60 s after the web interface answers, both containers | 21 to 41 MiB (2 to 6 MiB anonymous), 3 runs | 34 to 81 MiB (25 MiB anonymous in each run), 3 runs, and 89 MiB (1 earlier run) |

The times and the memory of the two setups overlap from one run to the next. The clear
difference is the size of the images. A web page for scanning only is as light at idle as recto.
What recto adds is not measured here: it is in the table below.

The sizes are those of the `linux/arm64` images. On `linux/amd64`, the compressed downloads are
62.4 MB for recto, 213.2 MB for scanservjs and 219.1 MB for the CUPS image. The unpacked sizes
for `linux/amd64` are not measured.

## What each part does

The table lists what the projects say about themselves in their own README and documentation.
It is not a complete comparison.

| | recto | scanservjs |
| --- | --- | --- |
| Print from a web page | Yes: PDF, JPEG and PNG, on any CUPS printer, without JavaScript | No built-in printing. Its README describes "a web UI frontend for your scanner". A custom pipeline can run `lp`: its configuration page has an example. |
| Scan from a web page | Yes: resolution, colors, source, PDF, PNG or JPEG, preview, area, feeder batches in one PDF | Yes: cropping, source, resolution, TIF, JPG, PNG, PDF and text with OCR, filters, multipage scanning |
| Printer and scanner for the operating systems | Yes: IPP Everywhere and AirPrint printer, eSCL scanner | Its README does not mention an eSCL server. The AirSane project does that (not measured). |
| Accounts and sign-in | Local accounts and OpenID Connect | HTTP basic authentication, with the users in its configuration file. Its recipes page describes it. No accounts. |
| Prices, quotas and usage reports | Yes | No |
| Save scans to a folder for Paperless-ngx | **Save to folder** on the scan page | File actions and a script that watches the output folder, described on its integration page, which names paperless-ng. Pipelines are described in its README and on its configuration page, and its recipes page has an upload to Paperless-ngx. |
| Interface languages | English and French | 17 languages in version 3.3.0 (English, Greek and the 15 that its README lists). Its settings menu offers 20 locales. |
| Container privileges | A read-only root file system, no capabilities, user 65532 (`compose.yml`). A USB scanner needs only its device node. | Its Docker page calls `--privileged` the simple way to reach a scanner, says that it gives the container full root access to the host, and recommends sharing the scanner over the network instead. |

## What scanservjs does better

Its README lists these features. Where the list says nothing, recto has no equivalent.

- **Text output with OCR.** It writes text files with Tesseract, besides TIF, JPG, PNG and PDF.
  recto writes PDF, PNG and JPEG.
- **Filters.** Autolevels, threshold and blur, with configurable overrides for formats and filters.
- **Double-sided collation** for multipage scans.
- **17 interface languages** in version 3.3.0: English, Greek, and the 15 that its README lists
  (Arabic, Czech, Dutch, French, German, Hungarian, Italian, Mandarin, Polish, Portuguese, Russian,
  Slovak, Spanish, Turkish and Ukrainian). Its settings menu offers 20 locales, because English,
  Portuguese and Chinese have regional variants. recto has two, English and French.
- **Images for `armv7`**, besides `amd64` and `arm64`. recto ships `amd64` and `arm64` only.
- **An OpenAPI description** with an explorer at `/api-docs`. The documentation of recto does not
  mention one.
- **Pipelines and actions** that run your own code on each scan. recto offers **Save to folder**
  on the scan page.

## What is not measured

- Memory and CPU while printing or scanning. Every number above is for an idle setup.
- AirSane. It has no official container image, and building it from source was not part of this
  work.
- A real printer or scanner. The setup used the CUPS-PDF virtual printer and the SANE `test`
  backend for both projects.
- `linux/amd64` run times, memory and unpacked sizes. All runs were on `linux/arm64`.

## Method and machine

| | |
| --- | --- |
| Date | 2026-12-20. The unpacked sizes and the check of the reconstruction are from 2026-12-21. |
| Machine | 8 `aarch64` cores, 9.7 GiB of memory, Debian 13, Linux 6.12 |
| Docker | Engine 29.10.1, with the containerd image store |
| Images | `ghcr.io/alixanneraud/recto:0.1.4`, `sbs20/scanservjs:v3.3.0`, `olbat/cupsd` pinned by digest |
| recto setup | `compose.yml` of the repository with the files of the [first print and scan tutorial](../tutorials/first-print-and-scan.md) that enable SANE's `test` backend, on new volumes |
| scanservjs setup | [`examples/comparison/compose-cups-scanservjs.yml`](https://github.com/AlixANNERAUD/recto/blob/main/examples/comparison/compose-cups-scanservjs.yml): the same CUPS service, and `sbs20/scanservjs:v3.3.0` with the same SANE `test` backend enabled, without `--privileged` |

The compose file of the scanservjs setup is a reconstruction. The file that produced the numbers
was not kept. The reconstruction starts, finds the virtual scanner (`scanimage -L` shows
`test:0`) and answered on port 8080 after 3.1 s in one check on 2026-12-21. The numbers on this
page were not produced with it.

The machine was not idle. Other programs ran on it, its load average was between 9 and 16, and
its swap was nearly full. The times are therefore upper bounds. Run the commands below on your
own machine before you rely on these numbers.

How each value was obtained:

- **Compressed size:** the sum of the `size` of the layers in the manifest of the platform's
  image, from `docker manifest inspect`.
- **Unpacked size:** the number of bytes of `docker export` of a container that was created and
  never started (`docker create`, then `docker export <container> | wc -c`). It counts the files
  of the image and the headers of the archive. The column `DISK USAGE` of `docker images` is
  larger, because with the containerd image store it counts the compressed layers and the
  unpacked layers.
- **Time until the web interface answers:** the time between `docker compose up -d` and the first
  answer `200` of a poll every 100 ms to recto's `/health` or to the root page of scanservjs.
  CUPS starts in parallel, so this is not the time until printing works.
- **Memory:** `memory.current` and the `anon` line of `memory.stat` in the control group of each
  container, read from the host 60 s after the first answer, summed over the two containers.
  `memory.current` includes the file pages that the kernel keeps in memory. `anon` is the memory
  that the processes allocated.

## Reproduce

For recto, follow the [first print and scan tutorial](../tutorials/first-print-and-scan.md) up to
step 3. Add `RECTO_IMAGE=ghcr.io/alixanneraud/recto:0.1.4` to the `.env` file, so that the
version is the one measured. Then time and measure:

```sh
docker compose down -v
start=$(date +%s.%N)
docker compose up -d
until curl -fs http://localhost:8080/health >/dev/null; do sleep 0.1; done
awk -v a="$start" -v b="$(date +%s.%N)" 'BEGIN { print "ready after", b - a, "s" }'
sleep 60
for c in $(docker compose ps -q); do
  id=$(docker inspect -f '{{.Id}}' "$c")
  echo "$(docker inspect -f '{{.Name}}' "$c")" \
    "$(cat /sys/fs/cgroup/system.slice/docker-$id.scope/memory.current)" \
    "$(awk '/^anon /{print $2}' /sys/fs/cgroup/system.slice/docker-$id.scope/memory.stat)"
done
```

For the other setup, use the same commands with the file of the scanservjs setup. From the root of
the repository:

```sh
export COMPOSE_FILE=examples/comparison/compose-cups-scanservjs.yml
docker compose down -v
start=$(date +%s.%N)
docker compose up -d
until curl -fs http://localhost:8080/ >/dev/null; do sleep 0.1; done
```

Then run the `awk` line and the `sleep 60` and `for` lines of the first block. The path of the
control group is the one of `systemd` with cgroup version 2. Memory is in bytes.

Unpacked size of an image:

```sh
container=$(docker create ghcr.io/alixanneraud/recto:0.1.4)
docker export "$container" | wc -c
docker rm "$container"
```
