<p align="left">
<img width=15% src="https://vialab.tech/img/vialab-logo-text.png" alt=“VIA-Lab” />
<i>Time Series Visual Analytics Project From VIA Lab at UC Davis </i>
</p>

# Speak to Draw

**Speak to Draw** is a multimodal visual analytics system for intuitive time-series querying and exploration.

## License

[The MIT License](https://github.com/via-cs/speak-to-draw/blob/main/LICENSE)

## Prerequisites

Make sure you have installed all of the following prerequisites on your development machine:

-   **Node.js (>= 22.15.0)** - [Download & Install Node.js](https://nodejs.org/en/download/) and the npm package manager.
-   **reqirements.txt**  

## Get Started

### Install

Download the repository

```bash
$ git clone https://github.com/via-cs/speak-to-draw
```

Install Prerequisites

```bash
$ pip install -r requirements.txt
```

```bash
$ npm install
```

```bash
$ cd frontend
$ npm install
```

To avoid version conflicts and dependency issues, we have locked the versions of all packages and their dependencies in `package-lock.json`. The execution of the `npm install` command will, by default, install all packages using exactly the same versions specified in the `package-lock.json`.

### Running Your Application

#### 1. Run Backend
```bash
$ cd backend
$ uvicorn main:app --reload --host 0.0.0.0 --port 8000 --reload
```

#### 2.Run Frontend

Open a new terminal

```bash
$ cd frontend
$ npm start
```

Your application should run on **port 3000** Go to [http://localhost:3000](http://localhost:3000) in your browser (Chrome recommended).

## Citation
