# NestJS_Zero
NestJS Zero to Hero — Cours Complet pour Débutants

Introduction
NestJS est un framework backend Node.js construit en TypeScript qui permet de créer des APIs REST robustes, maintenables et bien structurées. Il s'inspire directement d'Angular dans sa philosophie : modules, décorateurs, injection de dépendances. Si vous avez déjà touché Angular, NestJS vous semblera familier. Si vous débutez complètement, ce cours vous guide pas à pas depuis l'installation jusqu'à une API complète fonctionnelle.
Ce cours est conçu pour les étudiants en développement web et mobile qui veulent apprendre à construire un backend professionnel. Chaque section contient des explications, des exemples de code complets et des questions-réponses pour valider votre compréhension.

PARTIE 1 — Comprendre NestJS
Qu'est-ce que NestJS ?
NestJS est un framework Node.js qui utilise TypeScript par défaut. Il est construit au-dessus d'Express.js mais ajoute une couche d'architecture solide inspirée d'Angular. Là où Express vous laisse tout organiser comme vous voulez (ce qui conduit souvent à du code désorganisé), NestJS impose une structure claire et cohérente.
NestJS repose sur trois concepts fondamentaux que vous allez retrouver partout :
Les modules organisent l'application en blocs fonctionnels. Chaque fonctionnalité (utilisateurs, produits, commandes) est un module.
Les controllers reçoivent les requêtes HTTP entrantes et renvoient les réponses. Ils définissent les routes de votre API.
Les services contiennent la logique métier. Ils font le travail réel : interroger la base de données, faire des calculs, appeler des APIs externes.
Pourquoi choisir NestJS ?
NestJS est particulièrement pertinent dans ces cas :
Vous développez en TypeScript et voulez un backend cohérent avec votre frontend Angular. Vous voulez une architecture claire imposée par le framework plutôt que de tout inventer. Vous travaillez en équipe et avez besoin de conventions partagées. Vous voulez une documentation officielle excellente et une communauté active.
Questions-réponses — Partie 1
Q : Quelle est la différence entre NestJS et Express ?
R : Express est un framework minimaliste qui vous donne les outils de base sans imposer de structure. NestJS est construit au-dessus d'Express et ajoute une architecture modulaire, l'injection de dépendances et TypeScript natif. Express est plus flexible mais NestJS est plus structuré et adapté aux projets d'équipe.
Q : Faut-il connaître Angular pour apprendre NestJS ?
R : Non. Connaître Angular est un avantage car les deux partagent la même philosophie de décorateurs et de modules, mais NestJS s'apprend très bien sans connaître Angular. La connaissance de JavaScript ou TypeScript de base suffit.
Q : NestJS est-il adapté aux petits projets ?
R : Oui, même si NestJS brille surtout sur les projets moyens à grands. Pour un petit projet, la structure imposée peut sembler lourde au départ mais elle vous évite les mauvaises habitudes et rend le code facilement extensible.
Q : NestJS remplace-t-il Node.js ?
R : Non. NestJS est un framework qui s'exécute dans l'environnement Node.js. Il ne le remplace pas, il s'appuie dessus.

PARTIE 2 — Installation et premier projet
Prérequis
Avant de commencer, assurez-vous d'avoir installé sur votre machine :
Node.js version 18 ou supérieure. Vérifiez avec la commande node --version dans votre terminal.
npm version 9 ou supérieure. Vérifiez avec npm --version.
Un éditeur de code. Visual Studio Code est recommandé.
Installer le CLI NestJS
Le CLI NestJS est un outil en ligne de commande qui génère automatiquement la structure de votre projet et les fichiers nécessaires. Installez-le globalement avec cette commande :
bashnpm install -g @nestjs/cli
Vérifiez l'installation :
bashnest --version
Créer votre premier projet
bashnest new mon-premier-projet
Le CLI vous demande quel gestionnaire de paquets utiliser. Choisissez npm. Il crée ensuite un dossier avec toute la structure de base.
Entrez dans le dossier et lancez le projet :
bashcd mon-premier-projet
npm run start:dev
Ouvrez votre navigateur et allez sur http://localhost:3000. Vous devriez voir le message Hello World!. Votre premier serveur NestJS tourne.
Structure du projet généré
src/
├── app.controller.ts      → le controller principal
├── app.controller.spec.ts → les tests du controller
├── app.module.ts          → le module racine
├── app.service.ts         → le service principal
└── main.ts                → le point d'entrée de l'application
Le fichier main.ts est le point d'entrée. Il crée l'application NestJS et la met en écoute sur un port :
typescriptimport { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);
}
bootstrap();
Questions-réponses — Partie 2
Q : Que fait la commande npm run start:dev ?
R : Elle lance le serveur en mode développement avec le rechargement automatique. Chaque fois que vous modifiez un fichier et sauvegardez, le serveur redémarre automatiquement sans que vous ayez à le faire manuellement.
Q : Qu'est-ce que le module racine AppModule ?
R : C'est le module principal qui regroupe tous les autres modules de l'application. NestJS démarre toujours depuis ce module et charge tous les modules qui y sont déclarés.
Q : Peut-on changer le port 3000 ?
R : Oui. Dans le fichier main.ts, remplacez 3000 par le port de votre choix, par exemple app.listen(4000). Vous pouvez aussi utiliser une variable d'environnement : app.listen(process.env.PORT || 3000).
Q : À quoi sert le fichier .spec.ts ?
R : C'est le fichier de tests unitaires associé au controller. NestJS génère automatiquement un fichier de test pour chaque controller. Nous aborderons les tests plus tard dans ce cours.

PARTIE 3 — Les modules
Comprendre les modules
Un module NestJS est une classe décorée avec @Module(). Il regroupe un ensemble de fonctionnalités liées : ses controllers, ses services et ses dépendances externes. Pensez à un module comme à un dossier logique qui encapsule tout ce qui concerne une fonctionnalité de votre application.
Voici la structure du module racine généré :
typescriptimport { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';

@Module({
  imports: [],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
Le décorateur @Module() prend un objet avec quatre propriétés possibles :
imports : les autres modules dont ce module a besoin.
controllers : les controllers déclarés dans ce module.
providers : les services et autres providers déclarés dans ce module.
exports : les providers que ce module rend disponibles aux autres modules.
Créer un nouveau module
Générez un module avec le CLI :
bashnest generate module utilisateurs
Ou en abrégé :
bashnest g module utilisateurs
Le CLI crée automatiquement le fichier src/utilisateurs/utilisateurs.module.ts et l'importe dans AppModule. Voici ce que contient le fichier généré :
typescriptimport { Module } from '@nestjs/common';

@Module({})
export class UtilisateursModule {}
Questions-réponses — Partie 3
Q : Dois-je créer un module pour chaque fonctionnalité ?
R : Oui, c'est la bonne pratique recommandée par NestJS. Un module par fonctionnalité (utilisateurs, produits, commandes, authentification). Cela rend l'application modulaire, facile à maintenir et à tester.
Q : Quelle est la différence entre providers et exports dans un module ?
R : providers déclare les services disponibles à l'intérieur du module. exports rend certains de ces services disponibles aux autres modules qui importent ce module. Si vous ne mettez pas un service dans exports, il reste privé au module.
Q : Est-ce que je peux avoir plusieurs modules dans un seul fichier ?
R : Techniquement oui, mais c'est une très mauvaise pratique. Un fichier = un module. La convention NestJS est stricte sur ce point.
Q : Que se passe-t-il si j'oublie de déclarer un controller dans son module ?
R : NestJS ne le reconnaîtra pas et les routes définies dans ce controller ne seront pas disponibles. Vous obtiendrez une erreur 404 sur ces routes.

PARTIE 4 — Les controllers
Comprendre les controllers
Un controller est responsable de recevoir les requêtes HTTP et de retourner les réponses. Il définit les routes de votre API. Chaque route correspond à une méthode dans le controller.
Générez un controller avec le CLI :
bashnest g controller utilisateurs
Voici un controller complet avec les opérations CRUD de base :
typescriptimport {
  Controller,
  Get,
  Post,
  Put,
  Delete,
  Body,
  Param,
} from '@nestjs/common';
import { UtilisateursService } from './utilisateurs.service';
import { CreerUtilisateurDto } from './dto/creer-utilisateur.dto';

@Controller('utilisateurs')
export class UtilisateursController {
  constructor(private readonly utilisateursService: UtilisateursService) {}

  @Get()
  findAll() {
    return this.utilisateursService.findAll();
  }

  @Get(':id')
  findOne(@Param('id') id: string) {
    return this.utilisateursService.findOne(+id);
  }

  @Post()
  create(@Body() creerUtilisateurDto: CreerUtilisateurDto) {
    return this.utilisateursService.create(creerUtilisateurDto);
  }

  @Put(':id')
  update(@Param('id') id: string, @Body() updateDto: Partial<CreerUtilisateurDto>) {
    return this.utilisateursService.update(+id, updateDto);
  }

  @Delete(':id')
  remove(@Param('id') id: string) {
    return this.utilisateursService.remove(+id);
  }
}
Les décorateurs HTTP
@Get() — correspond à une requête HTTP GET
@Post() — correspond à une requête HTTP POST
@Put() — correspond à une requête HTTP PUT
@Delete() — correspond à une requête HTTP DELETE
@Patch() — correspond à une requête HTTP PATCH
Les décorateurs de paramètres
@Param('id') — récupère un paramètre de route (ex : /utilisateurs/5)
@Body() — récupère le corps de la requête
@Query() — récupère les paramètres de requête (ex : /utilisateurs?page=1)
@Headers() — récupère les en-têtes de la requête
Questions-réponses — Partie 4
Q : Que fait le +id dans findOne(+id) ?
R : Le paramètre id récupéré depuis l'URL est toujours une chaîne de caractères (string). Le + devant id est un raccourci TypeScript pour convertir cette chaîne en nombre. C'est équivalent à parseInt(id) ou Number(id).
Q : Quelle est la différence entre @Put() et @Patch() ?
R : @Put() est utilisé pour remplacer complètement une ressource (vous envoyez toutes les propriétés). @Patch() est utilisé pour mettre à jour partiellement une ressource (vous envoyez uniquement les propriétés à modifier).
Q : Peut-on avoir plusieurs controllers dans un même module ?
R : Oui. Un module peut déclarer plusieurs controllers. Par exemple un module commandes pourrait avoir un CommandesController et un LignesCommandeController.
Q : Comment NestJS construit-il l'URL complète d'une route ?
R : NestJS combine le préfixe du controller avec le chemin de la méthode. Si le controller a @Controller('utilisateurs') et la méthode a @Get('profil'), la route complète sera /utilisateurs/profil.

PARTIE 5 — Les services et l'injection de dépendances
Comprendre les services
Un service contient la logique métier de votre application. Il est séparé du controller pour respecter le principe de responsabilité unique : le controller gère les requêtes HTTP, le service fait le travail réel.
Générez un service :
bashnest g service utilisateurs
Voici un service complet avec des données en mémoire (sans base de données pour l'instant) :
typescriptimport { Injectable, NotFoundException } from '@nestjs/common';
import { CreerUtilisateurDto } from './dto/creer-utilisateur.dto';

export interface Utilisateur {
  id: number;
  nom: string;
  email: string;
}

@Injectable()
export class UtilisateursService {
  private utilisateurs: Utilisateur[] = [
    { id: 1, nom: 'Alice Kamdem', email: 'alice@uds.cm' },
    { id: 2, nom: 'Bob Fopa', email: 'bob@uds.cm' },
  ];

  findAll(): Utilisateur[] {
    return this.utilisateurs;
  }

  findOne(id: number): Utilisateur {
    const utilisateur = this.utilisateurs.find(u => u.id === id);
    if (!utilisateur) {
      throw new NotFoundException(`Utilisateur avec l'id ${id} introuvable`);
    }
    return utilisateur;
  }

  create(dto: CreerUtilisateurDto): Utilisateur {
    const nouvelUtilisateur: Utilisateur = {
      id: this.utilisateurs.length + 1,
      ...dto,
    };
    this.utilisateurs.push(nouvelUtilisateur);
    return nouvelUtilisateur;
  }

  update(id: number, dto: Partial<CreerUtilisateurDto>): Utilisateur {
    const utilisateur = this.findOne(id);
    Object.assign(utilisateur, dto);
    return utilisateur;
  }

  remove(id: number): { message: string } {
    const index = this.utilisateurs.findIndex(u => u.id === id);
    if (index === -1) {
      throw new NotFoundException(`Utilisateur avec l'id ${id} introuvable`);
    }
    this.utilisateurs.splice(index, 1);
    return { message: `Utilisateur ${id} supprimé avec succès` };
  }
}
L'injection de dépendances
Le décorateur @Injectable() indique à NestJS que ce service peut être injecté dans d'autres classes. NestJS gère automatiquement la création et le partage des instances.
Dans le controller, l'injection se fait via le constructeur :
typescriptconstructor(private readonly utilisateursService: UtilisateursService) {}
NestJS voit ce constructeur, crée automatiquement une instance de UtilisateursService et l'injecte. Vous n'avez jamais à écrire new UtilisateursService() vous-même.
Questions-réponses — Partie 5
Q : Pourquoi ne pas mettre la logique directement dans le controller ?
R : Séparer la logique dans un service permet de la réutiliser depuis plusieurs controllers, de la tester indépendamment et de rendre le code plus lisible. Un controller qui contient de la logique métier devient rapidement illisible.
Q : Que fait NotFoundException ?
R : C'est une exception NestJS qui retourne automatiquement une réponse HTTP 404 avec un message d'erreur formaté en JSON. NestJS possède plusieurs exceptions intégrées : BadRequestException (400), UnauthorizedException (401), ForbiddenException (403), NotFoundException (404), InternalServerErrorException (500).
Q : Quelle est la différence entre private et private readonly dans le constructeur ?
R : readonly empêche de réassigner la propriété après son initialisation dans le constructeur. C'est une bonne pratique car un service injecté ne devrait jamais être remplacé par une autre instance après la création du controller.
Q : Un service peut-il injecter un autre service ?
R : Oui, c'est très courant. Un CommandesService peut injecter UtilisateursService pour vérifier qu'un utilisateur existe avant de créer une commande. Il suffit que les deux services soient dans le même module ou que l'un soit exporté par son module.

PARTIE 6 — Les DTOs et la validation
Qu'est-ce qu'un DTO ?
Un DTO (Data Transfer Object) est une classe TypeScript qui définit la forme des données attendues dans une requête. Il sert de contrat entre le client et l'API.
Créez un dossier dto dans votre module et créez le fichier creer-utilisateur.dto.ts :
typescriptexport class CreerUtilisateurDto {
  nom: string;
  email: string;
  motDePasse: string;
}
Ajouter la validation avec class-validator
Installez les packages nécessaires :
bashnpm install class-validator class-transformer
Activez la validation globale dans main.ts :
typescriptimport { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { ValidationPipe } from '@nestjs/common';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.useGlobalPipes(new ValidationPipe());
  await app.listen(3000);
}
bootstrap();
Ajoutez les décorateurs de validation dans le DTO :
typescriptimport { IsString, IsEmail, MinLength, IsNotEmpty } from 'class-validator';

export class CreerUtilisateurDto {
  @IsNotEmpty({ message: 'Le nom est obligatoire' })
  @IsString()
  @MinLength(3, { message: 'Le nom doit contenir au moins 3 caractères' })
  nom: string;

  @IsNotEmpty({ message: "L'email est obligatoire" })
  @IsEmail({}, { message: "L'email doit être valide" })
  email: string;

  @IsNotEmpty({ message: 'Le mot de passe est obligatoire' })
  @MinLength(6, { message: 'Le mot de passe doit contenir au moins 6 caractères' })
  motDePasse: string;
}
Maintenant si un client envoie une requête sans respecter ces règles, NestJS retourne automatiquement une erreur 400 avec les messages d'erreur précis.
Questions-réponses — Partie 6
Q : Pourquoi utiliser des DTOs plutôt que de simples objets TypeScript ?
R : Les DTOs permettent de valider automatiquement les données entrantes, de documenter clairement ce que l'API attend, de séparer la forme des données de transfert de la forme des entités en base de données, et de transformer les données si nécessaire.
Q : Quelle est la différence entre un DTO et une entité TypeORM ?
R : Un DTO représente les données telles qu'elles entrent ou sortent de l'API (ce que le client envoie ou reçoit). Une entité représente la structure des données en base de données. Ce sont deux choses distinctes même si elles se ressemblent souvent.
Q : Que fait ValidationPipe dans main.ts ?
R : Il active la validation globale sur toutes les routes. Sans lui, les décorateurs @IsEmail(), @MinLength() etc. sont ignorés et n'ont aucun effet. C'est une étape obligatoire.
Q : Peut-on avoir un DTO pour la mise à jour différent du DTO de création ?
R : Oui et c'est recommandé. NestJS propose un utilitaire PartialType qui crée automatiquement un DTO de mise à jour où toutes les propriétés sont optionnelles : export class UpdateUtilisateurDto extends PartialType(CreerUtilisateurDto) {}.

PARTIE 7 — Connexion à PostgreSQL avec TypeORM
Installer les dépendances
bashnpm install @nestjs/typeorm typeorm pg
Configurer la connexion dans AppModule
typescriptimport { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UtilisateursModule } from './utilisateurs/utilisateurs.module';

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'postgres',
      host: process.env.DB_HOST || 'localhost',
      port: parseInt(process.env.DB_PORT) || 5432,
      username: process.env.DB_USER || 'postgres',
      password: process.env.DB_PASSWORD || 'motdepasse',
      database: process.env.DB_NAME || 'mabase',
      entities: [__dirname + '/**/*.entity{.ts,.js}'],
      synchronize: true,
    }),
    UtilisateursModule,
  ],
})
export class AppModule {}
Le paramètre synchronize: true crée automatiquement les tables en base de données selon vos entités. Attention : n'utilisez jamais synchronize: true en production car cela peut supprimer des données. Utilisez les migrations à la place.
Créer une entité
typescriptimport {
  Entity,
  Column,
  PrimaryGeneratedColumn,
  CreateDateColumn,
} from 'typeorm';

@Entity('utilisateurs')
export class Utilisateur {
  @PrimaryGeneratedColumn()
  id: number;

  @Column()
  nom: string;

  @Column({ unique: true })
  email: string;

  @Column()
  motDePasse: string;

  @CreateDateColumn()
  createdAt: Date;
}
Utiliser l'entité dans le module
typescriptimport { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { UtilisateursController } from './utilisateurs.controller';
import { UtilisateursService } from './utilisateurs.service';
import { Utilisateur } from './utilisateur.entity';

@Module({
  imports: [TypeOrmModule.forFeature([Utilisateur])],
  controllers: [UtilisateursController],
  providers: [UtilisateursService],
})
export class UtilisateursModule {}
Utiliser le repository dans le service
typescriptimport { Injectable, NotFoundException } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import { Utilisateur } from './utilisateur.entity';
import { CreerUtilisateurDto } from './dto/creer-utilisateur.dto';

@Injectable()
export class UtilisateursService {
  constructor(
    @InjectRepository(Utilisateur)
    private readonly utilisateurRepository: Repository<Utilisateur>,
  ) {}

  findAll(): Promise<Utilisateur[]> {
    return this.utilisateurRepository.find();
  }

  async findOne(id: number): Promise<Utilisateur> {
    const utilisateur = await this.utilisateurRepository.findOne({
      where: { id },
    });
    if (!utilisateur) {
      throw new NotFoundException(`Utilisateur ${id} introuvable`);
    }
    return utilisateur;
  }

  create(dto: CreerUtilisateurDto): Promise<Utilisateur> {
    const utilisateur = this.utilisateurRepository.create(dto);
    return this.utilisateurRepository.save(utilisateur);
  }

  async update(id: number, dto: Partial<CreerUtilisateurDto>): Promise<Utilisateur> {
    await this.utilisateurRepository.update(id, dto);
    return this.findOne(id);
  }

  async remove(id: number): Promise<{ message: string }> {
    await this.findOne(id);
    await this.utilisateurRepository.delete(id);
    return { message: `Utilisateur ${id} supprimé` };
  }
}
Questions-réponses — Partie 7
Q : Quelle est la différence entre repository.create() et repository.save() ?
R : create() instancie un objet entité en mémoire sans toucher la base de données. save() persiste cet objet en base. Il faut toujours appeler les deux : create() pour créer l'objet, puis save() pour l'enregistrer.
Q : Pourquoi les méthodes du service retournent-elles des Promise avec TypeORM ?
R : Parce que les opérations de base de données sont asynchrones. TypeORM utilise des Promises. Vous pouvez utiliser async/await ou retourner la Promise directement depuis le service (NestJS gère les deux).
Q : Que signifie synchronize: true et pourquoi est-ce dangereux en production ?
R : Avec synchronize: true, TypeORM modifie automatiquement le schéma de la base de données pour qu'il corresponde à vos entités à chaque démarrage. En production, si vous supprimez une colonne d'une entité, TypeORM supprimera cette colonne en base avec toutes ses données. Utilisez les migrations en production.
Q : Comment gérer les variables d'environnement pour ne pas exposer les credentials ?
R : Créez un fichier .env à la racine du projet avec vos credentials, ajoutez .env dans .gitignore, et installez @nestjs/config pour lire les variables d'environnement de façon sécurisée.

PARTIE 8 — Authentification JWT
Installer les dépendances
bashnpm install @nestjs/jwt @nestjs/passport passport passport-jwt bcrypt
npm install -D @types/passport-jwt @types/bcrypt
Créer le module d'authentification
bashnest g module auth
nest g service auth
nest g controller auth
Créer le DTO de connexion
typescriptimport { IsEmail, IsNotEmpty, MinLength } from 'class-validator';

export class LoginDto {
  @IsEmail()
  @IsNotEmpty()
  email: string;

  @IsNotEmpty()
  @MinLength(6)
  motDePasse: string;
}
Le service d'authentification
typescriptimport { Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import { InjectRepository } from '@nestjs/typeorm';
import { Repository } from 'typeorm';
import * as bcrypt from 'bcrypt';
import { Utilisateur } from '../utilisateurs/utilisateur.entity';
import { LoginDto } from './dto/login.dto';
import { CreerUtilisateurDto } from '../utilisateurs/dto/creer-utilisateur.dto';

@Injectable()
export class AuthService {
  constructor(
    @InjectRepository(Utilisateur)
    private readonly utilisateurRepository: Repository<Utilisateur>,
    private readonly jwtService: JwtService,
  ) {}

  async register(dto: CreerUtilisateurDto) {
    const hash = await bcrypt.hash(dto.motDePasse, 10);
    const utilisateur = this.utilisateurRepository.create({
      ...dto,
      motDePasse: hash,
    });
    await this.utilisateurRepository.save(utilisateur);
    return { message: 'Compte créé avec succès' };
  }

  async login(dto: LoginDto) {
    const utilisateur = await this.utilisateurRepository.findOne({
      where: { email: dto.email },
    });

    if (!utilisateur) {
      throw new UnauthorizedException('Email ou mot de passe incorrect');
    }

    const motDePasseValide = await bcrypt.compare(
      dto.motDePasse,
      utilisateur.motDePasse,
    );

    if (!motDePasseValide) {
      throw new UnauthorizedException('Email ou mot de passe incorrect');
    }

    const payload = { sub: utilisateur.id, email: utilisateur.email };
    const token = this.jwtService.sign(payload);

    return { access_token: token };
  }
}
Le guard JWT
typescriptimport { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
La stratégie JWT
typescriptimport { Injectable } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor() {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKey: process.env.JWT_SECRET || 'secret_temporaire',
    });
  }

  async validate(payload: any) {
    return { userId: payload.sub, email: payload.email };
  }
}
Le module Auth
typescriptimport { Module } from '@nestjs/common';
import { JwtModule } from '@nestjs/jwt';
import { PassportModule } from '@nestjs/passport';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { JwtStrategy } from './jwt.strategy';
import { Utilisateur } from '../utilisateurs/utilisateur.entity';

@Module({
  imports: [
    TypeOrmModule.forFeature([Utilisateur]),
    PassportModule,
    JwtModule.register({
      secret: process.env.JWT_SECRET || 'secret_temporaire',
      signOptions: { expiresIn: '24h' },
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, JwtStrategy],
})
export class AuthModule {}
Protéger une route avec le guard
typescriptimport { Controller, Get, UseGuards, Request } from '@nestjs/common';
import { JwtAuthGuard } from '../auth/jwt-auth.guard';

@Controller('profil')
export class ProfilController {
  @Get()
  @UseGuards(JwtAuthGuard)
  getProfil(@Request() req) {
    return req.user;
  }
}
Questions-réponses — Partie 8
Q : Qu'est-ce que bcrypt et pourquoi l'utiliser ?
R : bcrypt est un algorithme de hachage spécialement conçu pour les mots de passe. Il est lent intentionnellement pour rendre les attaques par force brute très coûteuses. Ne stockez jamais un mot de passe en clair dans une base de données. Toujours hacher avant d'enregistrer.
Q : Que contient le payload d'un token JWT ?
R : Le payload contient les informations que vous choisissez d'y inclure. En général : l'identifiant de l'utilisateur (sub), son email et parfois son rôle. Ne mettez jamais de mot de passe dans un payload JWT car il est lisible par n'importe qui qui décode le token (même si le token est signé et non falsifiable).
Q : Quelle est la durée de vie recommandée pour un token JWT ?
R : Pour un access token : 15 minutes à 24 heures selon le niveau de sécurité requis. Pour un refresh token : 7 à 30 jours. Dans ce cours nous utilisons 24 heures pour simplifier.
Q : Comment un client Angular envoie-t-il le token JWT dans ses requêtes ?
R : Il l'ajoute dans l'en-tête Authorization de chaque requête HTTP avec le format : Authorization: Bearer votre_token_ici. Dans Angular, cela se fait via un HttpInterceptor.

PARTIE 9 — Variables d'environnement
Installer ConfigModule
bashnpm install @nestjs/config
Créer le fichier .env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=monmotdepasse
DB_NAME=mabase
JWT_SECRET=un_secret_tres_long_et_aleatoire
PORT=3000
Ajoutez .env dans votre .gitignore immédiatement.
Configurer dans AppModule
typescriptimport { ConfigModule } from '@nestjs/config';

@Module({
  imports: [
    ConfigModule.forRoot({ isGlobal: true }),
    TypeOrmModule.forRoot({
      type: 'postgres',
      host: process.env.DB_HOST,
      port: parseInt(process.env.DB_PORT),
      username: process.env.DB_USER,
      password: process.env.DB_PASSWORD,
      database: process.env.DB_NAME,
      entities: [__dirname + '/**/*.entity{.ts,.js}'],
      synchronize: false,
    }),
  ],
})
export class AppModule {}
Questions-réponses — Partie 9
Q : Pourquoi ne jamais commit le fichier .env sur GitHub ?
R : Le fichier .env contient vos credentials de base de données, votre secret JWT et d'autres informations sensibles. Si ce fichier est poussé sur un dépôt public, n'importe qui peut accéder à votre base de données et usurper vos tokens. Ajoutez toujours .env dans .gitignore avant le premier commit.
Q : Comment partager les variables d'environnement avec les membres de l'équipe ?
R : Créez un fichier .env.example avec les noms des variables sans les valeurs réelles, et committez ce fichier. Chaque membre de l'équipe crée son propre .env local avec ses propres valeurs.
Q : Que fait isGlobal: true dans ConfigModule ?
R : Il rend le ConfigModule disponible dans tous les modules de l'application sans avoir à l'importer dans chaque module. Avec isGlobal: true, vous pouvez accéder aux variables d'environnement partout via process.env ou via ConfigService.

PARTIE 10 — Déploiement sur Railway
Préparer le projet pour la production
Créez un fichier Procfile à la racine :
web: npm run start:prod
Vérifiez que votre main.ts utilise le port dynamique :
typescriptawait app.listen(process.env.PORT || 3000);
Étapes de déploiement Railway

Créez un compte sur railway.app
Connectez votre compte GitHub
Cliquez sur "New Project" → "Deploy from GitHub repo"
Sélectionnez votre dépôt
Railway détecte automatiquement Node.js et installe les dépendances
Allez dans "Variables" et ajoutez toutes vos variables d'environnement
Railway génère une URL publique pour votre API

Connecter Supabase

Créez un compte sur supabase.com
Créez un nouveau projet
Dans "Settings → Database", copiez les credentials de connexion
Ajoutez ces valeurs dans les variables d'environnement Railway

Questions-réponses — Partie 10
Q : Pourquoi utiliser process.env.PORT pour le port en production ?
R : Railway et la plupart des plateformes de déploiement assignent dynamiquement un port à votre application via la variable d'environnement PORT. Si vous codez en dur le port 3000, votre application ne démarrera pas sur Railway.
Q : Railway est-il vraiment gratuit ?
R : Railway propose un tier gratuit avec 500 heures d'exécution par mois et 1 Go de RAM. C'est largement suffisant pour un projet étudiant. Au-delà, il faut passer à un plan payant.
Q : Comment voir les logs de mon application déployée sur Railway ?
R : Dans le tableau de bord Railway, cliquez sur votre service puis sur l'onglet "Logs". Vous verrez les logs en temps réel, ce qui est très utile pour déboguer des erreurs en production.

Récapitulatif général — Questions de révision finales
Q : Citez les trois concepts fondamentaux de NestJS.
R : Les modules, les controllers et les services (providers).
Q : Quelle commande permet de créer un nouveau module nommé produits ?
R : nest generate module produits ou nest g module produits.
Q : Quel décorateur Angular/NestJS marque une classe comme injectable ?
R : @Injectable().
Q : Quelle est la différence entre @Body() et @Param() dans un controller ?
R : @Body() extrait les données du corps de la requête (généralement en POST ou PUT). @Param() extrait les paramètres de l'URL (ex : l'id dans /utilisateurs/5).
Q : Que fait ValidationPipe dans main.ts ?
R : Il active la validation automatique des DTOs sur toutes les routes. Les décorateurs class-validator comme @IsEmail() et @MinLength() n'ont d'effet que si ValidationPipe est activé.
Q : Pourquoi ne jamais utiliser synchronize: true en production ?
R : Parce que TypeORM modifie ou supprime des colonnes automatiquement au démarrage pour synchroniser le schéma, ce qui peut entraîner une perte de données irréversible.
Q : Quelle est la commande pour lancer le projet en mode développement ?
R : npm run start:dev.
Q : Comment protéger une route avec JWT dans NestJS ?
R : En ajoutant le décorateur @UseGuards(JwtAuthGuard) sur la méthode du controller.
Q : Qu'est-ce qu'un DTO ?
R : Un Data Transfer Object est une classe TypeScript qui définit la forme et les règles de validation des données attendues dans une requête HTTP.
Q : Dans TypeORM, quelle est la différence entre repository.create() et repository.save() ?
R : create() instancie un objet en mémoire sans toucher la base de données. save() persiste cet objet en base. Les deux sont nécessaires pour enregistrer une nouvelle entité.

Ce cours a été conçu pour GeniusClassrooms. Reproduction autorisée avec mention de la source.
