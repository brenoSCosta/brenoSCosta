```nix
# Breno Costa, full-stack developer
{ config, pkgs, ... }:

{
  work = {
    focus = "web products, from database to screen";
    screen = [ "TypeScript" "React" "TanStack" "Tailwind" ];
    server = [ "Bun" "Elysia" "Drizzle" "PostgreSQL" ];
    infra = [ "AWS" "Terraform" "Docker" ];
  };

  # the rest lives in private repositories
  projects = {
    lindaflor = "online store, from catalog to checkout";
    comic-shelf = "my comic book collection, offline";
    medical-evaluation = "pre-appointment app for doctors";
  };

  system.nixos.enable = true;
  reading = [ "comics" ];
}
```

[lindaflor](https://github.com/brenoSCosta/lindaflor) · [comic-shelf](https://github.com/brenoSCosta/-comic-shelf) · [medical-evaluation](https://github.com/brenoSCosta/medical-evaluation)
