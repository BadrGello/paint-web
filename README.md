# Paint

A drawing app in your browser. Draw with a pen or with shapes, then change, copy, undo and save your picture.

![The paint app](images/paint-web.jpg)

- Pen, line, square, rectangle, circle, ellipse and triangle
- Pick colours and line width, and fill shapes
- Select, copy, paste and delete
- Undo and redo
- Save your drawing as XML or JSON and open it again later

The backend is Java with Spring Boot. It keeps track of the shapes. The frontend is React with Konva.

## Run it

You need Java 17 or newer and Node.js. Start both parts, each in its own terminal:

```bash
cd Paint_Backend
./mvnw spring-boot:run
```

```bash
cd Paint_Frontend
npm install
npm run dev
```

Then open http://localhost:5173.

## Made by

Badr Elsayed, Adham Anas, Nour Khaled and Ali El-Deen Maher, for a programming course at Alexandria University.
