
# Cadastro-
import org.mapstruct.Mapper;
import org.mapstruct.Mapping;

@Mapper
public interface ProdutoMapper {
    @Mapping(source = "codigo", target = "codigo")
    @Mapping(source = "descricao", target = "descricao")
    @Mapping(source = "preco", target = "preco")
    @Mapping(source = "unidade", target = "unidade")
    @Mapping(source = "pesoMedio", target = "pesoMedio")
    ProdutoDTO toDTO(Produto produto);

    @Mapping(source = "codigo", target = "codigo")
    @Mapping(source = "descricao", target = "descricao")
    @Mapping(source = "preco", target = "preco")
    @Mapping(source = "unidade", target = "unidade")
    @Mapping(source = "pesoMedio", target = "pesoMedio")
    Produto toEntity(ProdutoDTO produtoDTO);
}
