# Linux File Integrity: MD5 and SHA-256

## Project overview

This project documented a beginner cybersecurity lab completed in Kali Linux. The exercise demonstrated how a checksum could be used to detect changes to a file.

I created a text file, generated and saved its MD5 checksum, verified the original file, modified the file, and verified it again. I then appended a SHA-256 checksum to the same checksum file and investigated the warning produced when the MD5 utility read the mixed-format records.

## Lab environment

- Operating system: Kali Linux
- Virtualization: Oracle VirtualBox
- Shell: Bash
- Utilities: `mkdir`, `cd`, `echo`, `md5sum`, `sha256sum`, `cat`, `ls`, `cp`, and `cmp`
- Git version observed during project setup: 2.53.0

## Concepts practiced

- Linux directory and file operations
- Output redirection with `>` and `>>`
- MD5 checksum generation and verification
- Detecting file changes through checksum mismatch
- SHA-256 checksum generation
- Troubleshooting command-line syntax and checksum-format issues
- Comparing copied files with `cmp`

## Original lab walkthrough and results

### 1. Created the working directory

```bash
mkdir md5dir
cd md5dir/
```

### 2. Created the original file

```bash
echo "Hello World" > file1
```

The file initially contained:

```text
Hello World
```

### 3. Generated and saved the MD5 checksum

```bash
md5sum file1
md5sum file1 > hash
```

The MD5 checksum displayed for the original file was:

```text
e59ff97941044f85df5297e1c302d260
```

### 4. Verified the original file

The PDF printed the check option using a typographic dash. The first attempt with a single hyphen and `check` was rejected by `md5sum`. After consulting `md5sum --help`, I used the supported long option:

```bash
md5sum --check hash
```

The verification returned:

```text
file1: OK
```

### 5. Modified the original file

```bash
echo "Good Night" >> file1
cat file1
```

The file then contained:

```text
Hello World
Good Night
```

### 6. Verified the modified file

```bash
md5sum --check hash
```

The utility reported:

```text
file1: FAILED
md5sum: WARNING: 1 computed checksum did NOT match
```

The saved checksum represented the original contents. After the file was modified, its newly calculated checksum no longer matched the saved value.

## Optional SHA-256 experiment

I followed the PDF's optional instruction and appended a SHA-256 record to the existing `hash` file:

```bash
sha256sum file1 >> hash
```

I then checked the same file with the MD5 utility:

```bash
md5sum --check hash
```

The terminal reported a failed MD5 verification and an improperly formatted line.

The `hash` file contained records from two different checksum algorithms. The MD5 record did not match because `file1` had changed. The SHA-256 record was not an MD5-format checksum record, so `md5sum --check` could not parse it as one.

MD5 produces a 128-bit digest, normally represented by 32 hexadecimal characters. SHA-256 produces a 256-bit digest, normally represented by 64 hexadecimal characters.

The SHA-256 generation command itself completed. The warning occurred when the MD5 utility attempted to process the mixed-format checksum file.

## Troubleshooting observations

| Observation | What happened | Resolution or outcome |
|---|---|---|
| Check-option syntax | The attempted single-hyphen form was rejected with an invalid-option message. | I reviewed `md5sum --help` and used `md5sum --check hash`. |
| Nano command typo | I entered `nano.file1`, which was treated as a command name. | The command and filename needed a separating space. |
| File display typo | I entered `car original-lab/hash`. | I used `cat original-lab/hash` to display the file. |
| Directory path typo | An incorrectly typed directory name could not be accessed. | I corrected the path to `original-lab/`. |
| Mixed checksum records | `md5sum --check hash` reported one improperly formatted line after the SHA-256 record was appended. | The MD5 and SHA-256 records used different formats and should be stored separately for their respective verification utilities. |

## Preserved lab files

The `original-lab/` directory contains copies of the final `file1` and `hash` files from the exercise.

I compared the copies against the files in the original Kali lab directory using:

```bash
cmp ~/md5dir/file1 original-lab/file1 && echo "file1: IDENTICAL"
cmp ~/md5dir/hash original-lab/hash && echo "hash: IDENTICAL"
```

Both comparisons returned `IDENTICAL`, confirming that the copied files matched the source files byte-for-byte at the time of comparison.

## Selected terminal evidence

The screenshots below document the commands, outputs, and troubleshooting observed during the lab.

### Setup and file creation

![Directory created](screenshots/01-directory-created.webp)

![Directory navigation](screenshots/02-directory-navigation.webp)

![Original file created](screenshots/03-original-file-created.webp)

### MD5 generation and verification

![MD5 checksum generated](screenshots/04-md5-checksum-generated.webp)

![Checksum record saved](screenshots/05-checksum-record-saved.webp)

![Check-option error and help output](screenshots/06-check-option-error-and-help.webp)

![Original integrity verification passed](screenshots/07-original-integrity-passed.webp)

### Modification and failed verification

![Good Night appended](screenshots/08-good-night-appended.webp)

![Modified file contents](screenshots/09-modified-file-contents.webp)

![Modified file integrity verification failed](screenshots/10-modified-file-integrity-failed.webp)

### SHA-256 experiment and preservation

![SHA-256 checksum appended](screenshots/11-sha256-appended.webp)

![Mixed checksum format warning](screenshots/12-mixed-checksum-format-warning.webp)

![Final checksum file contents](screenshots/13-final-checksum-file.webp)

![Copied files compared](screenshots/14-copied-files-compared.webp)

## Key takeaways

- A checksum mismatch showed that the file contents no longer matched the saved checksum.
- A checksum match supported the integrity check for the file at the time it was verified.
- MD5 and SHA-256 records were not interchangeable in the same `md5sum --check` input.
- Command syntax and option formatting mattered when using Linux utilities.
- The lab provided practical experience interpreting errors and checking copied files.

MD5 is not considered collision-resistant and should not be relied on for security-sensitive integrity protection. SHA-256 is the more appropriate choice for modern integrity-checking workflows.

## Project outcome

I completed the original MD5 lab, detected a file modification, generated a SHA-256 checksum, and investigated the errors and warnings encountered during the exercise. This repository preserves the final lab files and selected terminal evidence.

The intermediate version of this project will be developed separately from this original exercise.
